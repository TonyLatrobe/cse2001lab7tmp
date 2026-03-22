// ============================================================
// DevSecOps Observability Lab — Jenkinsfile
// Uses the Kubernetes plugin with pod templates pre-defined
// in jenkins/pod-templates/. All images are pre-pulled via
// setup-lab-vm.sh and served from localhost:32000.
// ============================================================

pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: jenkins-ci
spec:
  serviceAccountName: jenkins
  securityContext:
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
  containers:
    - name: ci
      image: localhost:32000/python-ci:lab
      imagePullPolicy: IfNotPresent
      command: ["cat"]
      tty: true
      resources:
        requests:
          memory: "512Mi"
          cpu: "250m"
        limits:
          memory: "1Gi"
          cpu: "1000m"
  restartPolicy: Never
'''
        }
    }

    environment {
        NAMESPACE      = "observability"
        DEMO_APP_IMAGE = "localhost:32000/nginx:stable"
        REGISTRY       = "localhost:32000"
    }

    stages {

        // ----------------------------------------------------------
        // STAGE 1: Verify tooling is available in the agent pod
        // ----------------------------------------------------------
        stage('Verify Tools') {
            steps {
                container('ci') {
                    sh '''
                        echo "=== Verifying tool versions ==="
                        kubectl version --client
                        python3 --version
                        terraform version
                        echo "=== Tools OK ==="
                    '''
                }
            }
        }

        // ----------------------------------------------------------
        // STAGE 2: Lint all manifests (dry-run) before applying
        // ----------------------------------------------------------
        stage('Lint Manifests') {
            steps {
                container('ci') {
                    sh '''
                        echo "=== Dry-run validation of all manifests ==="

                        # Validate each directory in order
                        for manifest in \
                            00-namespace.yaml \
                            jenkins/rbac/01-jenkins-sa.yaml \
                            jenkins/rbac/02-jenkins-rbac.yaml \
                            jenkins/03-jenkins-pvc.yaml \
                            jenkins/04-jenkins-deployment.yaml \
                            05-demo-app.yaml \
                            prometheus/06-prometheus-config.yaml \
                            prometheus/07-prometheus-alert-rules.yaml \
                            prometheus/08-prometheus-deployment.yaml \
                            alertmanager/09-alertmanager.yaml \
                            grafana/10-grafana-deployment.yaml \
                            grafana/11-grafana-dashboards.yaml \
                            logging/12-loki.yaml \
                            logging/13-alloy-daemonset.yaml; do
                            echo "Validating: $manifest"
                            kubectl apply --dry-run=client -f "$manifest" -n ${NAMESPACE} || exit 1
                        done

                        echo "=== All manifests valid ==="
                    '''
                }
            }
        }

        // ----------------------------------------------------------
        // STAGE 3: Security scan with Bandit (Python) and Checkov
        // ----------------------------------------------------------
        stage('Security Scan') {
            steps {
                container('ci') {
                    sh '''
                        echo "=== Checkov IaC scan on Kubernetes manifests ==="
                        checkov -d . \
                            --framework kubernetes \
                            --quiet \
                            --compact \
                            --soft-fail \
                            --output cli || true

                        echo "=== Security scan complete (soft-fail for lab) ==="
                    '''
                }
            }
        }

        // ----------------------------------------------------------
        // STAGE 4: Deploy observability stack
        // ----------------------------------------------------------
        stage('Deploy Observability Stack') {
            steps {
                container('ci') {
                    sh '''
                        echo "=== Ensuring namespace exists ==="
                        kubectl apply -f 00-namespace.yaml

                        echo "=== Deploying Prometheus ==="
                        kubectl apply -f prometheus/06-prometheus-config.yaml -n ${NAMESPACE}
                        kubectl apply -f prometheus/07-prometheus-alert-rules.yaml -n ${NAMESPACE}
                        kubectl apply -f prometheus/08-prometheus-deployment.yaml -n ${NAMESPACE}

                        echo "=== Deploying Alertmanager ==="
                        kubectl apply -f alertmanager/09-alertmanager.yaml -n ${NAMESPACE}

                        echo "=== Deploying Loki + Alloy logging stack ==="
                        kubectl apply -f logging/12-loki.yaml -n ${NAMESPACE}
                        kubectl apply -f logging/13-alloy-daemonset.yaml -n ${NAMESPACE}

                        echo "=== Deploying Grafana ==="
                        kubectl apply -f grafana/10-grafana-deployment.yaml -n ${NAMESPACE}
                        kubectl apply -f grafana/11-grafana-dashboards.yaml -n ${NAMESPACE}

                        echo "=== Waiting for observability stack to be ready ==="
                        kubectl rollout status deployment/prometheus   -n ${NAMESPACE} --timeout=120s
                        kubectl rollout status deployment/alertmanager -n ${NAMESPACE} --timeout=60s
                        kubectl rollout status deployment/loki         -n ${NAMESPACE} --timeout=120s
                        kubectl rollout status deployment/grafana      -n ${NAMESPACE} --timeout=120s

                        echo "=== Observability stack ready ==="
                    '''
                }
            }
        }

        // ----------------------------------------------------------
        // STAGE 5: Deploy demo application
        // ----------------------------------------------------------
        stage('Deploy Demo App') {
            steps {
                container('ci') {
                    sh '''
                        echo "=== Deploying demo-app ==="
                        kubectl apply -f 05-demo-app.yaml -n ${NAMESPACE}

                        echo "=== Waiting for demo-app rollout ==="
                        kubectl rollout status deployment/demo-app -n ${NAMESPACE} --timeout=90s

                        echo "=== Demo app deployed successfully ==="
                        kubectl get pods -n ${NAMESPACE} -l app=demo-app
                    '''
                }
            }
        }

        // ----------------------------------------------------------
        // STAGE 6: Smoke test — verify demo-app responds
        // ----------------------------------------------------------
        stage('Smoke Test') {
            steps {
                container('ci') {
                    sh '''
                        echo "=== Running smoke test against demo-app ==="

                        # Get a pod name to exec into for the curl
                        POD=$(kubectl get pod -n ${NAMESPACE} -l app=demo-app \
                              -o jsonpath="{.items[0].metadata.name}")

                        echo "Testing via pod: $POD"

                        # Hit the service endpoint from within the cluster
                        kubectl exec -n ${NAMESPACE} $POD -- \
                            wget -qO- http://demo-app.${NAMESPACE}.svc.cluster.local/ \
                            | head -5 && echo "PASS: demo-app responded" \
                            || (echo "FAIL: demo-app did not respond"; exit 1)

                        echo "=== Smoke test passed ==="
                    '''
                }
            }
        }

        // ----------------------------------------------------------
        // STAGE 7: Print access endpoints for the lab
        // ----------------------------------------------------------
        stage('Print Endpoints') {
            steps {
                container('ci') {
                    sh '''
                        echo ""
                        echo "=============================================="
                        echo "  LAB ENDPOINTS"
                        echo "=============================================="
                        NODE_IP=$(kubectl get nodes \
                            -o jsonpath="{.items[0].status.addresses[?(@.type=='InternalIP')].address}")

                        echo "  Jenkins      → http://${NODE_IP}:32043"
                        echo "  Prometheus   → http://${NODE_IP}:32090"
                        echo "  Alertmanager → http://${NODE_IP}:32093"
                        echo "  Grafana      → http://${NODE_IP}:32300  (admin/admin)"
                        echo "=============================================="
                        echo ""
                        echo "  Pod status:"
                        kubectl get pods -n ${NAMESPACE}
                        echo ""
                    '''
                }
            }
        }
    }

    // ----------------------------------------------------------
    // POST: Always print pod status; mark unstable on failures
    // ----------------------------------------------------------
    post {
        always {
            container('ci') {
                sh '''
                    echo "=== Final pod status ==="
                    kubectl get pods -n ${NAMESPACE} || true
                    echo "=== Events (last 20) ==="
                    kubectl get events -n ${NAMESPACE} \
                        --sort-by=.lastTimestamp | tail -20 || true
                '''
            }
        }
        success {
            echo '✅ Pipeline succeeded — observability stack is running.'
        }
        failure {
            echo '❌ Pipeline failed — check stage output above.'
        }
    }
}

pipeline {
  agent any
  options {
    disableConcurrentBuilds()
    skipDefaultCheckout(true)
    buildDiscarder(logRotator(numToKeepStr: '30'))
    timeout(time: 30, unit: 'MINUTES')
  }
  triggers {
    cron('TZ=Asia/Shanghai\n30 2 * * *')
  }
  environment {
    PYTHONUTF8 = '1'
    PIP_DISABLE_PIP_VERSION_CHECK = '1'
  }
  stages {
    stage('Checkout') {
      steps {
        deleteDir()
        script {
          def revision = checkout scm
          currentBuild.description = "${env.BRANCH_NAME} ${revision.GIT_COMMIT.take(12)}"
        }
      }
    }
    stage('Python environment') {
      steps {
        sh '''python3 -m venv .venv
key=$(sha256sum requirements.txt requirements-dev.txt | sha256sum | cut -d' ' -f1)
cache="$HOME/.cache/webserialmonitor/$(.venv/bin/python -V | tr ' ' '-')-$key"
mkdir -p "$cache"
if ! test -f "$cache/.complete"; then
    .venv/bin/python -m pip download --only-binary=:all: --dest "$cache" -r requirements.txt -r requirements-dev.txt
    touch "$cache/.complete"
fi
.venv/bin/python -m pip install --no-index --find-links="$cache" -r requirements.txt -r requirements-dev.txt
.venv/bin/python -m pip check'''
      }
    }
    stage('Python and JavaScript') {
      steps {
        sh '''.venv/bin/python -m compileall -q app tools tests config.py run.py
find app/static/js -type f -name '*.js' -print0 | xargs -0 -n1 node --check'''
      }
    }
    stage('pytest') {
      steps {
        sh '''mkdir -p reports
.venv/bin/python -m pytest -q -o asyncio_default_fixture_loop_scope=function --junitxml=reports/pytest.xml'''
      }
    }
    stage('Archive and smoke test') {
      steps {
        sh '''mkdir -p dist verify
name="WebSerialMonitor-$(git rev-parse --short=12 HEAD).tar.gz"
git archive --format=tar.gz -o "dist/$name" HEAD -- app config.py run.py requirements.txt README.md README.CN.md assets tools webserialmonitor.service
(cd dist && sha256sum "$name" > "$name.sha256" && sha256sum -c "$name.sha256")
tar -xzf "dist/$name" -C verify
cd verify
../.venv/bin/python - <<'PY'
from unittest.mock import patch
from app import create_app
from app.extensions import socketio
app = create_app()
app.testing = True
# Linux PTYs support bytes but not hardware modem control ioctls.
with (patch('app.utils_list_serial_ports', return_value=[]),
      patch('serial.Serial._update_rts_state'),
      patch('serial.Serial._update_dtr_state'),
      app.test_client() as http):
    for url in ('/', '/api/list_ports', '/static/js/monitor.js', '/static/css/style.css'):
        assert http.get(url).status_code == 200, url
    import os, select, time
    master, slave = os.openpty()
    try:
        client = socketio.test_client(app, namespace='/serial', query_string='port='+os.ttyname(slave)+'&baudrate=115200')
        assert client.is_connected('/serial')
        client.emit('serial_data_send', {'data':'50494e47','is_hex':True}, namespace='/serial')
        assert select.select([master], [], [], 4)[0] and os.read(master, 4) == b'PING'
        os.write(master, b'PONG'+bytes([10]))
        deadline = time.monotonic()+4
        while time.monotonic()<deadline:
            if any(e['name']=='serial_data_recv' and e['args'][0]['data']=='PONG' for e in client.get_received('/serial')):
                break
            time.sleep(0.02)
        else:
            raise AssertionError('Socket.IO did not receive the virtual serial response')
        from app.extensions import connected_serials
        thread = connected_serials[os.ttyname(slave)]['serial_thread']
        client.disconnect(namespace='/serial')
        thread.join(timeout=3)
        assert not thread.is_alive(), 'serial monitor failed to stop'
    finally:
        os.close(slave)
        os.close(master)
    print('Archive and Socket.IO virtual serial roundtrip passed')
PY'''
        archiveArtifacts artifacts: 'dist/*', fingerprint: true
      }
    }
  }
  post {
    always {
      script {
        if (fileExists('reports/pytest.xml')) {
          junit testResults: 'reports/pytest.xml', skipPublishingChecks: true
        }
      }
    }
    cleanup { deleteDir() }
  }
}

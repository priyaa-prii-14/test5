pipeline {
agent any

environment {
DOCKER_IMAGE = &#39;nehapmca/exp5repo&#39;
DOCKER_CREDENTIALS = &#39;dockerhub_credentials&#39;
}

stages {

stage(&#39;Checkout&#39;) {
steps {
git branch: &#39;main&#39;,
url: &#39;https://github.com/nehhaaa58/exp5-2.git&#39;
}
}

stage(&#39;Build Application&#39;) {
steps {
echo &#39;Building the application...&#39;
bat &#39;dir&#39;

}
}

stage(&#39;Build Docker Image&#39;) {
steps {
bat &#39;docker build -t %DOCKER_IMAGE%:latest .&#39;
}
}

stage(&#39;Push Docker Image&#39;) {
steps {
withCredentials([
usernamePassword(
credentialsId: &#39;dockerhub_credentials&#39;,
usernameVariable: &#39;DOCKER_USER&#39;,
passwordVariable: &#39;DOCKER_PASS&#39;
)
]) {
bat &#39;docker login -u %DOCKER_USER% -p %DOCKER_PASS%&#39;
bat &#39;docker push %DOCKER_IMAGE%:latest&#39;
bat &#39;docker logout&#39;
}
}
}
}

post {
success {
echo &#39;Pipeline executed successfully!&#39;
}

failure {
echo &#39;Pipeline execution failed!&#39;
}
}
}

#!/usr/bin/env groovy

@Library("jenkins-shared-lib") // Global library declaration
//library identifier: "jenkins-shared-lib@master", retriever: modernSCM([$class: "GitSCMSource", remote: "https://github.com/PeterOyelegbin/jenkins-shared-lib.git", credentialsID: "github-cred"]) // Individual library declaration

def gv

pipeline {
  agent any
  //tools {
    //maven "maven-3.9"
  //}
  environment {
    NEW_VERSION = "1.0.3"
    //GITHUB_CREDENTIALS = credentials('github-cred')
  }
  parameters {
    //string(name: 'VERSION', defaultValue: '', description: 'version to deploy on Prod')
    choice(name: 'VERSION', choices: ['1.1.0', '1.2.0', '1.3.0'], description: '')
    booleanParam(name: 'PRODUCTION', defaultValue: false, description: '')
  }
  stages {
    stage("init") {
      steps {
        checkout scm
        script {
          gv = load 'script.groovy'
        }
      }
    }
    stage("test") {
      when {
        expression {env.GIT_BRANCH && (env.GIT_BRANCH.endsWith('dev') || env.GIT_BRANCH.endsWith('main'))}
      }
      steps {
        echo "test stage with version ${NEW_VERSION}."
      }
    }
    stage("build") {
      when {
        expression {env.GIT_BRANCH && (env.GIT_BRANCH.endsWith('main'))}
      }
      steps {
        script {
          buildApp()
          // buildImage "peteroyelegbin/dotnetapp:1.0"
          // dockerLogin()
          // dockerPush "peteroyelegbin/dotnetapp:1.0"
        }
      }
    }
    stage("deploy") {
      when {
        expression {params.PRODUCTION == true}
      }
      input {
        message "Select the environment to deploy to"
        ok "Done"
        parameters {choice(name: 'ENV', choices: ['dev', 'staging', 'prod'], description: '')}
      }
      steps {
        script {
          gv.deployApp()
          echo "Deploying to ${ENV}"
          def dockerCmd = 'docker run -p 3080:3080 -d peteroyelegbin/dotnetapp:1.0'
          // sshagent(["ec2-server-key"]){
            // sh "ssh -o StrictHostKeyChecking=no ec2-user@172.81.23.6 ${dockerCmd}"
          // }
        }
      }
    }
  }
  //post {
    //always {
      //
    //}
    //success {
      // 
    //}
    //failure {
      //
    //}
  //}
}

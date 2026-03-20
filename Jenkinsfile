@Library('jenkins-shared-library')acc_id

def configMap[
    component : 'user',
    environment: 'dev'
]

if(env.BRANCH_NAME.equalsIgnoreCase('main')){
    echo "already building in main branch"
}
else{
    nodejsEKSPipeline(configMap);
}

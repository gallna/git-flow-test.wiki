
# Deployments

```@plantuml
node "production-environment"
node "staging-environment"
node "release-candidate"
node "some-feature-environment" as environment
note left
  <b>feature environment</b> (option)
  ====
  Environment created for **feature branch** with **pull-request**
  * up and running as long as it necessery
  * can be auto deleted after i.e. 6 hours
end note
frame "git branch" {
  artifact master
  artifact development
  artifact release
  package "feature-branch" {
    artifact "feature-some-feature"
    [feature-some-feature] -right-> [pull-request]
  }
}

master --> [production-environment]
development --> [staging-environment]
release --> [release-candidate]
[pull-request] --> environment
```

![git-flow](https://nurelm.com/wp-content/uploads/2015/05/git-flow.png)
![deployment branchhttps://confluence.atlassian.com/bamboo/files/289277495/423592024/2/1398652934577/BranchDeploymentsProcessFlow.png)
![wds-git-flow](https://webdevstudios.com/wp-content/uploads/2015/05/wds-git-flow.png)

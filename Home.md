Welcome to the mdot-vagrant wiki!


|Local State|Action(s) taken|Resulting Local State|
|-----------|---------------|---------------------|
|Fresh      |Vagrant up     |Gets up-to-date develop branch|
|Uncommitted local changes, notinitial deleted|vagrant reload --provision|Gets rid of the local change|
|Uncommitted local changes|vagant destroy, vagrant up|Gets rid of the local change|
|Committed local changes on develop, notinitial deleted|vagrant reload --provision|Gets rid of the local change|
|Committed local changes on develop|vagrant destroy, vagrant up|Gets rid of the local change|
|Committed local changes not on develop, notinitial deleted|vagrant reload --provision|Gets rid of change but leaves me on other branch|
|Committed local changes not on develop|vagrant destroy, vagrant up|Gets rid of change but leaves me on other branch|
|notinitial is present but no installed apps are, notinitial deleted|vagrant reload --provision|fails because branch isn't there|
|notinitial is present but no installed apps are|vagrant destroy, vagrant up|Ends in a detached state|
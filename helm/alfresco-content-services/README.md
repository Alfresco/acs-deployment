---
title: alfresco-content-services
parent: Charts
grand_parent: Helm
---

# alfresco-content-services

![Version: 10.9.0](https://img.shields.io/badge/Version-10.9.0-informational?style=flat-square) ![AppVersion: 26.2.4](https://img.shields.io/badge/AppVersion-26.2.4-informational?style=flat-square)

A Helm chart for deploying Alfresco Content Services

Please refer to the [documentation](https://github.com/Alfresco/acs-deployment/blob/master/docs/helm/README.md) for information on the Helm charts and deployment instructions.

**Homepage:** <https://www.alfresco.com>

## Source Code

* <https://github.com/Alfresco/acs-deployment>

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://alfresco.github.io/alfresco-helm-charts/ | activemq | 4.2.1 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-control-center(alfresco-adf-app) | 0.9.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-digital-workspace(alfresco-adf-app) | 0.9.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-ai-transformer | 3.9.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-audit-storage | 0.12.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-common | 6.0.0-alpha.3 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-connector-cic | 0.2.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-connector-ms365 | 3.9.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-connector-msteams | 2.9.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-repository | 2.1.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-search-community | 0.5.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-search-enterprise | 5.5.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-search(alfresco-search-service) | 6.4.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | share(alfresco-share) | 3.1.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-sync-service | 8.1.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | alfresco-transform-service | 2.10.0-alpha.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | elasticsearch(elastic) | 0.7.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | postgresql(postgres) | 0.8.0 |
| https://alfresco.github.io/alfresco-helm-charts/ | postgresql-sync(postgres) | 0.8.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| activemq.adminUser.existingSecretName | string | `"acs-alfresco-cs-brokersecret"` |  |
| activemq.adminUser.password | string | `"admin"` | Default password for the embedded broker admin user |
| activemq.adminUser.user | string | `"admin"` | Default username for the embedded broker admin user |
| activemq.enabled | bool | `true` |  |
| activemq.image.repository | string | `"quay.io/alfresco/alfresco-activemq"` |  |
| activemq.image.tag | string | `"6.2.9-jre17-rockylinux8"` |  |
| activemq.nameOverride | string | `"activemq"` |  |
| alfresco-ai-transformer.enabled | bool | `false` | toggle deploying Alfresco ai transformer for more details about configuration check https://github.com/Alfresco/alfresco-helm-charts/tree/main/charts/alfresco-ai-transformer |
| alfresco-ai-transformer.fullnameOverride | string | `"alfresco-intelligence-service"` | Enforce static resource naming in AIS so the ATS trouter can be given the URL of the service |
| alfresco-ai-transformer.image.repository | string | `"quay.io/alfresco/alfresco-ai-docker-engine"` |  |
| alfresco-ai-transformer.image.tag | string | `"3.4.6"` |  |
| alfresco-ai-transformer.messageBroker.existingConfigMap.name | string | `"alfresco-infrastructure"` | Name of the configmap which holds the message broker URL |
| alfresco-ai-transformer.messageBroker.existingSecret.name | string | `"acs-alfresco-cs-brokersecret"` | Name of the configmap which holds the message broker credentials |
| alfresco-ai-transformer.sfs.existingConfigMap.keys.url | string | `"SFS_URL"` | Name of the key within the configmap which holds the sfs url |
| alfresco-ai-transformer.sfs.existingConfigMap.name | string | `"alfresco-infrastructure"` | Name of the configmap which holds the ATS shared filestore URL |
| alfresco-audit-storage.enabled | bool | `true` |  |
| alfresco-audit-storage.image.repository | string | `"quay.io/alfresco/alfresco-audit-storage"` |  |
| alfresco-audit-storage.image.tag | string | `"1.3.5"` |  |
| alfresco-audit-storage.index.existingConfigMap.keys.url | string | `"AUDIT_ELASTICSEARCH_URL"` |  |
| alfresco-audit-storage.index.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-audit-storage.index.existingSecret.keys.password | string | `"AUDIT_ELASTICSEARCH_PASSWORD"` |  |
| alfresco-audit-storage.index.existingSecret.keys.username | string | `"AUDIT_ELASTICSEARCH_USERNAME"` |  |
| alfresco-audit-storage.index.existingSecret.name | string | `"alfresco-aas-elasticsearch-secret"` |  |
| alfresco-audit-storage.messageBroker.existingConfigMap.name | string | `"alfresco-infrastructure"` | Name of the configmap which holds the message broker URL |
| alfresco-audit-storage.messageBroker.existingSecret.name | string | `"acs-alfresco-cs-brokersecret"` | Name of the configmap which holds the message broker credentials |
| alfresco-audit-storage.nameOverride | string | `"alfresco-audit-storage"` |  |
| alfresco-connector-cic.ats.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-connector-cic.bulkIngester.enabled | bool | `false` |  |
| alfresco-connector-cic.bulkIngester.image.repository | string | `"quay.io/alfresco/alfresco-cic-connector-bulk-ingester"` |  |
| alfresco-connector-cic.bulkIngester.image.tag | string | `"1.0.2"` |  |
| alfresco-connector-cic.db.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-connector-cic.db.existingSecret.name | string | `"alfresco-cs-database"` |  |
| alfresco-connector-cic.enabled | bool | `false` | Toggle deploying Alfresco Content Connector for Intelligence Cloud (CIC). Brings up live-ingester, bulk-ingester and nucleus-sync. See https://github.com/Alfresco/alfresco-helm-charts/tree/main/charts/alfresco-connector-cic |
| alfresco-connector-cic.liveIngester.image.repository | string | `"quay.io/alfresco/alfresco-cic-connector-live-ingester"` |  |
| alfresco-connector-cic.liveIngester.image.tag | string | `"1.0.2"` |  |
| alfresco-connector-cic.messageBroker.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-connector-cic.messageBroker.existingSecret.name | string | `"acs-alfresco-cs-brokersecret"` |  |
| alfresco-connector-cic.nucleusSync.enabled | bool | `true` |  |
| alfresco-connector-cic.nucleusSync.image.repository | string | `"quay.io/alfresco/alfresco-cic-connector-nucleus-sync"` |  |
| alfresco-connector-cic.nucleusSync.image.tag | string | `"1.0.2"` |  |
| alfresco-connector-cic.repository.authType | string | `"basic"` |  |
| alfresco-connector-cic.repository.existingConfigMap.keys.url | string | `"REPOSITORY_URL"` |  |
| alfresco-connector-cic.repository.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-connector-ms365.enabled | bool | `false` | Enable/Disable Alfresco Content Connector for Microsoft 365 |
| alfresco-connector-ms365.image.repository | string | `"quay.io/alfresco/alfresco-ooi-service"` |  |
| alfresco-connector-ms365.image.tag | string | `"2.1.5"` |  |
| alfresco-connector-ms365.repository.existingConfigMap.keys.host | string | `"repo_svc_name"` | Name of the key in the configmap which points to the repository service hostname |
| alfresco-connector-ms365.repository.existingConfigMap.keys.port | string | `"repo_svc_port"` | Name of the key in the configmap which points to the repository service port |
| alfresco-connector-ms365.repository.existingConfigMap.name | string | `"alfresco-infrastructure"` | Name of the configmap which hold the repository connection details |
| alfresco-connector-msteams.enabled | bool | `false` | Enable/Disable Alfresco Content Connector for Microsoft Teams |
| alfresco-connector-msteams.image.repository | string | `"quay.io/alfresco/alfresco-ms-teams-service"` |  |
| alfresco-connector-msteams.image.tag | string | `"2.1.5"` |  |
| alfresco-control-center.enabled | bool | `true` |  |
| alfresco-control-center.env.APP_CONFIG_AUTH_TYPE | string | `"BASIC"` |  |
| alfresco-control-center.env.APP_CONFIG_PROVIDER | string | `"ECM"` |  |
| alfresco-control-center.env.BASE_PATH | string | `"/control-center"` |  |
| alfresco-control-center.image.pullPolicy | string | `"IfNotPresent"` |  |
| alfresco-control-center.image.repository | string | `"quay.io/alfresco/alfresco-control-center"` |  |
| alfresco-control-center.image.tag | string | `"11.0.0"` |  |
| alfresco-control-center.ingress.hosts[0].paths[0].path | string | `"/control-center"` |  |
| alfresco-control-center.ingress.hosts[0].paths[0].pathType | string | `"Prefix"` |  |
| alfresco-control-center.ingress.tls | list | `[]` |  |
| alfresco-control-center.nameOverride | string | `"alfresco-cc"` |  |
| alfresco-digital-workspace.enabled | bool | `true` |  |
| alfresco-digital-workspace.env.APP_CONFIG_AUTH_TYPE | string | `"BASIC"` |  |
| alfresco-digital-workspace.env.APP_CONFIG_PROVIDER | string | `"ECM"` |  |
| alfresco-digital-workspace.env.BASE_PATH | string | `"/workspace"` |  |
| alfresco-digital-workspace.image.pullPolicy | string | `"IfNotPresent"` |  |
| alfresco-digital-workspace.image.repository | string | `"quay.io/alfresco/alfresco-digital-workspace"` |  |
| alfresco-digital-workspace.image.tag | string | `"8.0.0"` |  |
| alfresco-digital-workspace.ingress.hosts[0].paths[0].path | string | `"/workspace"` |  |
| alfresco-digital-workspace.ingress.hosts[0].paths[0].pathType | string | `"Prefix"` |  |
| alfresco-digital-workspace.ingress.tls | list | `[]` |  |
| alfresco-digital-workspace.nameOverride | string | `"alfresco-dw"` |  |
| alfresco-repository.autoscaling.kedaDisableIdle | bool | `true` |  |
| alfresco-repository.configuration.db.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-repository.configuration.db.existingSecret.name | string | `"alfresco-cs-database"` |  |
| alfresco-repository.configuration.messageBroker.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-repository.configuration.messageBroker.existingSecret.name | string | `"acs-alfresco-cs-brokersecret"` |  |
| alfresco-repository.configuration.repository.existingConfigMap | string | `"repository"` |  |
| alfresco-repository.configuration.repository.existingSecrets[0].key | string | `"license.lic"` |  |
| alfresco-repository.configuration.repository.existingSecrets[0].name | string | `"repository-secrets"` |  |
| alfresco-repository.configuration.repository.existingSecrets[0].purpose | string | `"acs-license"` |  |
| alfresco-repository.configuration.repository.existingSecrets[1].key | string | `"MAIL_PASSWORD"` |  |
| alfresco-repository.configuration.repository.existingSecrets[1].name | string | `"outbound-email"` |  |
| alfresco-repository.configuration.repository.existingSecrets[1].purpose | string | `"property:mail.password"` |  |
| alfresco-repository.configuration.search.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-repository.configuration.search.existingSecret.keys.password | string | `"SEARCH_PASSWORD"` |  |
| alfresco-repository.configuration.search.existingSecret.keys.solr-secret | string | `nil` | Only needed when authenticating against Solr's legacy tracking webscripts API: set to SOLR_SECRET for the Community profile (see community_values.yaml) or when switching to legacy Search Services (Solr) |
| alfresco-repository.configuration.search.existingSecret.keys.username | string | `"SEARCH_USERNAME"` |  |
| alfresco-repository.configuration.search.existingSecret.name | string | `"alfresco-search-secret"` |  |
| alfresco-repository.configuration.search.flavor | string | `"elasticsearch"` |  |
| alfresco-repository.image.repository | string | `"quay.io/alfresco/alfresco-content-repository"` |  |
| alfresco-repository.image.tag | string | `"26.2.4"` |  |
| alfresco-repository.nameOverride | string | `"alfresco-repository"` |  |
| alfresco-repository.persistence.accessModes | list | `["ReadWriteMany"]` | Specify a storageClass for dynamic provisioning |
| alfresco-repository.persistence.baseSize | string | `"20Gi"` |  |
| alfresco-repository.persistence.enabled | bool | `true` | Persist repository data |
| alfresco-search-community.db.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-search-community.db.existingSecret.name | string | `"alfresco-cs-database"` |  |
| alfresco-search-community.enabled | bool | `false` | Elasticsearch batch indexing for ACS Community. Mutually exclusive with `alfresco-search` (Solr) and `alfresco-search-enterprise` (which defaults to enabled); enabling it alongside either fails the render. Requires `elasticsearch.enabled: true` and `alfresco-repository.configuration.search.flavor: elasticsearch`. |
| alfresco-search-community.environment.ALFRESCO_CONTENT_TRANSFORM_URLPATH | string | `"/service/api/solr/textContent"` |  |
| alfresco-search-community.index.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-search-community.index.existingSecret.name | string | `"alfresco-search-secret"` |  |
| alfresco-search-community.nameOverride | string | `"alfresco-search-community"` |  |
| alfresco-search-community.repository.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-search-community.repository.sharedSecret | object | `{"existingSecret":{"keys":{"sharedSecret":"SOLR_SECRET"},"name":"alfresco-search-secret"}}` | Shared secret authenticating the batch indexer against the repository's legacy Solr tracking webscripts API - must match alfresco-repository's configuration.search.solr-secret (here, global.search.sharedSecret via the shared alfresco-search-secret). |
| alfresco-search-enterprise.ats.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-search-enterprise.enabled | bool | `true` |  |
| alfresco-search-enterprise.liveIndexing.content.image.tag | string | `"5.9.0"` |  |
| alfresco-search-enterprise.liveIndexing.mediation.image.tag | string | `"5.9.0"` |  |
| alfresco-search-enterprise.liveIndexing.metadata.image.tag | string | `"5.9.0"` |  |
| alfresco-search-enterprise.liveIndexing.path.image.tag | string | `"5.9.0"` |  |
| alfresco-search-enterprise.messageBroker.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-search-enterprise.messageBroker.existingSecret.name | string | `"acs-alfresco-cs-brokersecret"` |  |
| alfresco-search-enterprise.nameOverride | string | `"alfresco-search-enterprise"` |  |
| alfresco-search-enterprise.reindexing.db.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-search-enterprise.reindexing.db.existingSecret.name | string | `"alfresco-cs-database"` |  |
| alfresco-search-enterprise.reindexing.enabled | bool | `true` |  |
| alfresco-search-enterprise.reindexing.image.tag | string | `"5.9.0"` |  |
| alfresco-search-enterprise.reindexing.repository.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-search-enterprise.search.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-search-enterprise.search.existingSecret.name | string | `"alfresco-search-secret"` |  |
| alfresco-search.alfresco-insight-zeppelin.enabled | bool | `false` |  |
| alfresco-search.enabled | bool | `false` | Search Services (`alfresco-search`) is no longer supported for Enterprise edition starting with ACS v26 |
| alfresco-search.external.host | string | `nil` | Host dns/ip of the external solr6 instance. |
| alfresco-search.external.port | string | `nil` | Port of the external solr6 instance. |
| alfresco-search.ingress.basicAuth | string | `nil` | Default solr basic auth user/password: admin / admin You can create your own with htpasswd utility & encode it with base64. Example: `echo -n "$(htpasswd -nbm admin admin)" | base64 | tr -d '\n'` basicAuth: YWRtaW46JGFwcjEkVVJqb29uS00kSEMuS1EwVkRScFpwSHB2a3JwTDd1Lg== |
| alfresco-search.ingress.enabled | bool | `false` | Alfresco Search services endpoint ('/solr') |
| alfresco-search.ingress.tls | list | `[]` |  |
| alfresco-search.insightEngineImage.repository | string | `"quay.io/alfresco/insight-engine"` |  |
| alfresco-search.insightEngineImage.tag | string | `nil` |  |
| alfresco-search.nameOverride | string | `"alfresco-search"` |  |
| alfresco-search.repository.existingConfigMap.keys.host | string | `"repo_svc_name"` |  |
| alfresco-search.repository.existingConfigMap.keys.port | string | `"repo_svc_port"` |  |
| alfresco-search.repository.existingConfigMap.keys.securecomms | string | `"SEARCH_SECURECOMMS"` |  |
| alfresco-search.repository.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-search.repository.existingSecret.keys.sharedSecret | string | `"SOLR_SECRET"` |  |
| alfresco-search.repository.existingSecret.name | string | `"alfresco-search-secret"` |  |
| alfresco-search.searchServicesImage.repository | string | `"quay.io/alfresco/search-services"` |  |
| alfresco-search.searchServicesImage.tag | string | `nil` |  |
| alfresco-sync-service.database.existingConfigMap.keys.url | string | `"SYNC_DATABASE_URL"` |  |
| alfresco-sync-service.database.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-sync-service.database.existingSecret.name | string | `"alfresco-cs-sync"` |  |
| alfresco-sync-service.enabled | bool | `true` | Toggle deployment of Alfresco Sync Service (Desktop-Sync) Check [Alfresco Sync Service Documentation](https://github.com/Alfresco/alfresco-helm-charts/tree/main/charts/alfresco-sync-service) |
| alfresco-sync-service.image.tag | string | `"5.3.7"` |  |
| alfresco-sync-service.messageBroker.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-sync-service.messageBroker.existingSecret.name | string | `"acs-alfresco-cs-brokersecret"` |  |
| alfresco-sync-service.replicaCount | int | `1` |  |
| alfresco-sync-service.repository.existingConfigMap.keys.host | string | `"repo_svc_name"` |  |
| alfresco-sync-service.repository.existingConfigMap.keys.port | string | `"repo_svc_port"` |  |
| alfresco-sync-service.repository.existingConfigMap.name | string | `"alfresco-infrastructure"` |  |
| alfresco-transform-service.enabled | bool | `true` |  |
| alfresco-transform-service.filestore.enabled | bool | `true` | Declares the alfresco-shared-file-store used by the content repository and transform service |
| alfresco-transform-service.filestore.image.repository | string | `"quay.io/alfresco/alfresco-shared-file-store"` |  |
| alfresco-transform-service.filestore.image.tag | string | `"4.4.5"` |  |
| alfresco-transform-service.filestore.persistence.data.mountPath | string | `"/tmp/Alfresco"` |  |
| alfresco-transform-service.filestore.persistence.data.subPath | string | `"alfresco-content-services/filestore-data"` |  |
| alfresco-transform-service.filestore.persistence.enabled | bool | `true` | Persist filestore data |
| alfresco-transform-service.filestore.replicaCount | int | `1` | To have more than 1 replica persistence should support `ReadWriteMany` access mode |
| alfresco-transform-service.filestore.strategy.type | string | `"Recreate"` | Strategy must be set to Recreate when persistence supports only `ReadWriteOnce` access mode. If `ReadWriteMany` is supported, then it can be set to RollingUpdate. |
| alfresco-transform-service.imagemagick.enabled | bool | `true` | Declares the alfresco-imagemagick service used by the content repository to transform image files |
| alfresco-transform-service.imagemagick.image.repository | string | `"quay.io/alfresco/alfresco-imagemagick"` |  |
| alfresco-transform-service.imagemagick.image.tag | string | `"5.4.5"` |  |
| alfresco-transform-service.libreoffice.enabled | bool | `true` | Declares the alfresco-libreoffice service used by the content repository to transform office files |
| alfresco-transform-service.libreoffice.image.repository | string | `"quay.io/alfresco/alfresco-libreoffice"` |  |
| alfresco-transform-service.libreoffice.image.tag | string | `"5.4.5"` |  |
| alfresco-transform-service.messageBroker.existingConfigMap.name | string | `"alfresco-infrastructure"` | Name of the configmap which holds the ATS shared filestore URL |
| alfresco-transform-service.messageBroker.existingSecret.name | string | `"acs-alfresco-cs-brokersecret"` |  |
| alfresco-transform-service.nameOverride | string | `"alfresco-transform-service"` |  |
| alfresco-transform-service.pdfrenderer.enabled | bool | `true` | Declares the alfresco-pdf-renderer service used by the content repository to transform pdf files |
| alfresco-transform-service.pdfrenderer.image.repository | string | `"quay.io/alfresco/alfresco-pdf-renderer"` |  |
| alfresco-transform-service.pdfrenderer.image.tag | string | `"5.4.5"` |  |
| alfresco-transform-service.tika.enabled | bool | `true` | Declares the alfresco-tika service used by the content repository to transform office files |
| alfresco-transform-service.tika.image.repository | string | `"quay.io/alfresco/alfresco-tika"` |  |
| alfresco-transform-service.tika.image.tag | string | `"5.4.5"` |  |
| alfresco-transform-service.transformmisc.enabled | bool | `true` | Declares the alfresco-tika service used by the content repository to transform office files |
| alfresco-transform-service.transformmisc.image.repository | string | `"quay.io/alfresco/alfresco-transform-misc"` |  |
| alfresco-transform-service.transformmisc.image.tag | string | `"5.4.5"` |  |
| alfresco-transform-service.transformrouter.enabled | bool | `true` | Declares the alfresco-transform-router service used by the content repository to route transformation requests |
| alfresco-transform-service.transformrouter.image.repository | string | `"quay.io/alfresco/alfresco-transform-router"` |  |
| alfresco-transform-service.transformrouter.image.tag | string | `"4.4.5"` |  |
| alfresco-transform-service.transformrouter.livenessProbe.path | string | `"/transform/config"` | Overrride liveness probe endpoint to work around https://alfresco.atlassian.net/browse/ACS-7269 |
| alfresco-transform-service.transformrouter.replicaCount | int | `2` |  |
| config.repository.additionalGlobalProperties | object | `{}` |  |
| config.repository.configMapName | string | `"repository"` |  |
| database.configMapName | string | `"alfresco-infrastructure"` | Name of the secret managed by this chart |
| database.driver | string | `nil` | Postgresql jdbc driver name ex: org.postgresql.Driver. It should be available in the container image. |
| database.existingSecretName | string | `nil` | An existing secret that contains DATABASE_USERNAME and DATABASE_PASSWORD keys. When using embedded postgres you need to also set `postgresql.existingSecret`. |
| database.external | bool | `false` | Enable using an external database for Alfresco Content Services. Must disable `postgresql.enabled` when true. |
| database.password | string | `nil` | External Postgresql database password |
| database.secretName | string | `"alfresco-cs-database"` | Name of the secret managed by this chart |
| database.sync.configMapName | string | `"alfresco-infrastructure"` | Name of the secret managed by this chart |
| database.sync.driver | string | `nil` | Postgresql jdbc driver name ex: org.postgresql.Driver. It should be available in the container image. |
| database.sync.existingSecretName | string | `nil` | An existing secret that contains DATABASE_USERNAME and DATABASE_PASSWORD keys. |
| database.sync.password | string | `nil` | External Postgresql database password |
| database.sync.secretName | string | `"alfresco-cs-sync"` | Name of the secret managed by this chart |
| database.sync.url | string | `nil` | External Postgresql jdbc url ex: `jdbc:postgresql://oldfashioned-mule-postgresql-acs:5432/alfresco` |
| database.sync.user | string | `nil` | External Postgresql database user |
| database.url | string | `nil` | External Postgresql jdbc url ex: `jdbc:postgresql://oldfashioned-mule-postgresql-acs:5432/alfresco` |
| database.user | string | `nil` | External Postgresql database user |
| dtas.additionalArgs[0] | string | `"--tb=short"` |  |
| dtas.config.assertions.aas.audit_host | string | `"{{ include \"alfresco-content-services.audit.serviceName\" $ }}"` |  |
| dtas.config.assertions.aas.elasticsearch_host | string | `"{{ include \"alfresco-content-services.audit.elasticsearchUrl\" $ }}"` |  |
| dtas.config.assertions.acs.edition | string | `"Enterprise"` |  |
| dtas.config.assertions.acs.identity | bool | `false` |  |
| dtas.config.assertions.acs.modules[0].id | string | `"org_alfresco_device_sync_repo"` |  |
| dtas.config.assertions.acs.modules[0].installed | bool | `true` |  |
| dtas.config.assertions.acs.modules[0].version | string | `"5.3.5"` |  |
| dtas.config.assertions.acs.modules[1].id | string | `"org.alfresco.integrations.google.docs"` |  |
| dtas.config.assertions.acs.modules[1].installed | bool | `true` |  |
| dtas.config.assertions.acs.modules[1].version | string | `"4.1.0"` |  |
| dtas.config.assertions.acs.modules[2].id | string | `"alfresco-aos-module"` |  |
| dtas.config.assertions.acs.modules[2].installed | bool | `true` |  |
| dtas.config.assertions.acs.modules[2].version | string | `"3.4.1"` |  |
| dtas.config.assertions.acs.version | string | `"26.2.4"` |  |
| dtas.config.assertions.adw.base_path | string | `"/workspace"` |  |
| dtas.config.config.host | string | `"http://traefik.traefik.svc.cluster.local"` |  |
| dtas.config.config.password | string | `"admin"` |  |
| dtas.config.config.username | string | `"admin"` |  |
| dtas.enabled | bool | `false` | Enables the deployment test suite which can run via `helm test` |
| dtas.image.pullPolicy | string | `"IfNotPresent"` |  |
| dtas.image.repository | string | `"quay.io/alfresco/alfresco-deployment-test-automation-scripts"` |  |
| dtas.image.tag | string | `"v1.9.1"` |  |
| elasticsearch.elasticsearch.image.repository | string | `"elasticsearch"` |  |
| elasticsearch.elasticsearch.image.tag | string | `"8.17.10"` |  |
| elasticsearch.elasticsearch.ingress.enabled | bool | `false` | toggle deploying elasticsearch-audit ingress |
| elasticsearch.elasticsearch.persistence.baseSize | string | `"4Gi"` |  |
| elasticsearch.elasticsearch.persistence.enabled | bool | `true` |  |
| elasticsearch.enabled | bool | `true` | Enables the embedded elasticsearch cluster |
| elasticsearch.kibana.enabled | bool | `false` |  |
| elasticsearch.kibana.image.repository | string | `"kibana"` |  |
| elasticsearch.kibana.image.tag | string | `"8.17.10"` |  |
| elasticsearch.kibana.ingress.enabled | bool | `true` |  |
| elasticsearch.kibana.ingress.hosts[0].paths[0].path | string | `"/kibana"` |  |
| elasticsearch.kibana.ingress.hosts[0].paths[0].pathType | string | `"ImplementationSpecific"` |  |
| elasticsearch.kibana.serverBasePath | string | `"/kibana"` |  |
| elasticsearch.nameOverride | string | `"elasticsearch"` |  |
| global.alfrescoRegistryPullSecrets | string | `nil` | If a private image registry a secret can be defined and passed to kubernetes, see: https://github.com/Alfresco/acs-deployment/blob/a924ad6670911f64f1bba680682d266dd4ea27fb/docs/helm/eks-deployment.md#docker-registry-secret |
| global.auditIndex.existingSecretName | string | `nil` | Name of an existing secret that contains AUDIT_ELASTICSEARCH_USERNAME and AUDIT_ELASTICSEARCH_PASSWORD keys. |
| global.auditIndex.password | string | `nil` | set password for authentication against the external elasticsearch service for audit indexing |
| global.auditIndex.secretName | string | `"alfresco-aas-elasticsearch-secret"` | Name of the secret managed by this chart |
| global.auditIndex.url | string | `nil` | set this URL if you have an external elasticsearch for audit indexing |
| global.auditIndex.username | string | `nil` | set usernname for authentication against the external elasticsearch service for audit indexing |
| global.ingressClassName | string | `"nginx"` | Ingress class name to be used for all ingresses created by this chart. You can override it for each sub-chart if needed, usually via `ingress.className` value in the corresponding sub-chart. Default is still set to `nginx` for backward compatibility, but it is recommended to set it to `traefik` or whatever ingress controller you are using in your cluster. |
| global.known_urls | list | `["https://localhost","http://localhost"]` | list of trusted URLs. URLs a re used to configure Cross-origin protections Also the first entry is considered the main hosting domain of the platform. |
| global.mail | object | `{"host":null,"password":null,"port":587,"protocol":"smtp","smtp":{"auth":true,"starttls":{"enable":true}},"smtps":{"auth":true},"username":"anonymous"}` | For a full information of configuring the outbound email system, please search this topic in https://docs.hyland.com/p/alfresco |
| global.mail.host | string | `nil` | SMTP server to use for the system to send outgoing email |
| global.mail.port | int | `587` | SMTP server port |
| global.mail.protocol | string | `"smtp"` | SMTP protocol to use. Either smtp or smtps |
| global.search.existingSecretName | string | `nil` | Name of an existing secret that contains SOLR_SECRET key when flavour is solr6 or SEARCH_USERNAME and SEARCH_PASSWORD keys. |
| global.search.flavor | string | `nil` | set the type of search service used externally (solr6 or elasticsearch) |
| global.search.password | string | `nil` | Set password for authentication against the external elasticsearch service |
| global.search.secretName | string | `"alfresco-search-secret"` | Name of the secret managed by this chart |
| global.search.securecomms | string | `"secret"` | set the security level used with the external search service (secret, none or https) |
| global.search.sharedSecret | string | `nil` | Mandatory secret to provide when using Solr search with 'secret' security level. Also used, regardless of search flavour, to authenticate against the repository's legacy Solr tracking webscripts API - required when alfresco-search-community (Elasticsearch batch indexing) is enabled. |
| global.search.url | string | `nil` | set this URL if you have an external search service |
| global.search.username | string | `nil` | Set username for authentication against the external elasticsearch service |
| global.security.allowInsecureImages | bool | `true` | Required when using bitnami images from legacy repository |
| global.strategy.rollingUpdate.maxSurge | int | `1` |  |
| global.strategy.rollingUpdate.maxUnavailable | int | `0` |  |
| infrastructure.configMapName | string | `"alfresco-infrastructure"` |  |
| keda.components | list | `[]` | The list of components that will be scaled by KEDA (chart names) |
| messageBroker.brokerName | string | `nil` | name of the message broker as set in the Broker configuration |
| messageBroker.existingSecretName | string | `nil` | Name of an existing secret that contains BROKER_USERNAME and BROKER_PASSWORD keys. and optionally the credentials to the web console (can be the same as broker access). |
| messageBroker.password | string | `nil` | External message broker password |
| messageBroker.restAPITemplate | string | `nil` | the template used internally by KEDA ActiveMQ scaler to query the broker queue size the KEDA internal default is: http://{{.ManagementEndpoint}}/api/jolokia/read/org.apache.activemq:type=Broker,brokerName={{.BrokerName}},destinationType=Queue,destinationName={{.DestinationName}}/QueueSize |
| messageBroker.secretName | string | `"acs-alfresco-cs-brokersecret"` | Name of the secret managed by this chart |
| messageBroker.url | string | `nil` | Enable using an external message broker for Alfresco Content Services. Must disable `activemq.enabled`. |
| messageBroker.user | string | `nil` | External message broker user |
| messageBroker.webConsole | string | `nil` | URL of the web console interface for the external message broker Your broker we console interface should respond to URl built using the `restAPITemplate` below where `.ManagementEndpoint` evaluates to the `webConsole`value below. |
| postgresql-sync.auth.database | string | `"syncservice-postgresql"` |  |
| postgresql-sync.auth.password | string | `"admin"` |  |
| postgresql-sync.auth.username | string | `"alfresco"` |  |
| postgresql-sync.enabled | bool | `true` | Toggle creation of the "in-cluster" test postgresql instance for Alfresco Sync service |
| postgresql-sync.image.pullPolicy | string | `"IfNotPresent"` |  |
| postgresql-sync.image.repository | string | `"postgres"` |  |
| postgresql-sync.image.tag | string | `"17.9"` |  |
| postgresql-sync.nameOverride | string | `"postgresql-sync"` |  |
| postgresql-sync.primary.persistence.accessModes[0] | string | `"ReadWriteOnce"` |  |
| postgresql-sync.primary.persistence.baseSize | string | `"8Gi"` |  |
| postgresql-sync.primary.persistence.data.mountPath | string | `"/var/lib/postgresql/data"` |  |
| postgresql-sync.primary.persistence.data.subPath | string | `"alfresco-sync-service/database-data"` |  |
| postgresql-sync.primary.persistence.enabled | bool | `true` |  |
| postgresql-sync.primary.persistence.existingClaim | string | `nil` |  |
| postgresql-sync.primary.persistence.storageClass | string | `nil` |  |
| postgresql-sync.primary.resources.limits.cpu | string | `"4"` |  |
| postgresql-sync.primary.resources.limits.memory | string | `"4Gi"` |  |
| postgresql-sync.primary.resources.requests.cpu | string | `"250m"` |  |
| postgresql-sync.primary.resources.requests.memory | string | `"1Gi"` |  |
| postgresql-sync.primary.service.name | string | `"postgresql-sync"` |  |
| postgresql.auth.database | string | `"alfresco"` |  |
| postgresql.auth.password | string | `"alfresco"` |  |
| postgresql.auth.username | string | `"alfresco"` |  |
| postgresql.enabled | bool | `true` | Toggle embedded postgres for Alfresco Content Services repository |
| postgresql.image.pullPolicy | string | `"IfNotPresent"` |  |
| postgresql.image.repository | string | `"postgres"` |  |
| postgresql.image.tag | string | `"17.9"` |  |
| postgresql.nameOverride | string | `"postgresql-acs"` |  |
| postgresql.primary.persistence.accessModes | list | `["ReadWriteOnce"]` | defines type of access required by the persistent volume [Access_Modes] (https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) |
| postgresql.primary.persistence.baseSize | string | `"8Gi"` |  |
| postgresql.primary.persistence.data.mountPath | string | `"/var/lib/postgresql/data"` |  |
| postgresql.primary.persistence.data.subPath | string | `"alfresco-content-services/database-data"` |  |
| postgresql.primary.persistence.enabled | bool | `true` |  |
| postgresql.primary.persistence.existingClaim | string | `nil` | provide an existing persistent volume claim name to persist SQL data Make sure the root folder has the appropriate permissions/ownership set. |
| postgresql.primary.persistence.storageClass | string | `nil` | set the storageClass to use for dynamic provisioning. setting it to null means "default storageClass". |
| postgresql.primary.resources.limits.cpu | string | `"8"` |  |
| postgresql.primary.resources.limits.memory | string | `"8Gi"` |  |
| postgresql.primary.resources.requests.cpu | string | `"500m"` |  |
| postgresql.primary.resources.requests.memory | string | `"1Gi"` |  |
| prometheus.url | string | `nil` | URL of the prometheus server (must be reachable by KEDA pods) |
| share.enabled | bool | `true` | toggle deploying Alfresco Share UI |
| share.image.repository | string | `"quay.io/alfresco/alfresco-share"` |  |
| share.image.tag | string | `"26.2.4"` |  |
| share.nameOverride | string | `"share"` |  |
| share.repository.existingConfigMap.keys.host | string | `"repo_svc_name"` | Name of the key in the configmap which points to the repository service hostname |
| share.repository.existingConfigMap.keys.port | string | `"repo_svc_port"` | Name of the key in the configmap which points to the repository service port |
| share.repository.existingConfigMap.name | string | `"alfresco-infrastructure"` | Name of the configmap which hold the repository connection details |

Alfresco Content Service will be deployed in a Kubernetes cluster. This cluster
needs a at least 32GB memory to split among below pods:

* 2 x repository
* 1 x share
* 1 x search
* 2 x pdfrenderer
* 2 x imagemagick
* 2 libreoffice
* 2 tika
* 2 misc
* 1 x postgresql
* 1 activemq

> Note: this is the default settings but requirements can be lowered by
dropping the `replicaCount` value to 1 for each service.

Default CPU and memory requirements for each pods are set as low as we think is
reasonable. If you need to tweak the resource allocation you can use the
`resources.limits.cpu` & `resources.limits.memory` for each component of the
platform. Remember that most of them are running in JAVA VM so you might want
to also raise the JVM memory settings (-Xmx) which is possible using pods'
environment variables.

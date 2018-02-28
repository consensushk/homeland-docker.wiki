```
app_name=ConsensusHK · 共識香港
domain=consensushk.com
https=true
default_locale=zh-TW
auto_locale=false
github_token=[oauth-clientid]
github_secret=[oauth-secret]
## split with comma (,)
admin_emails=admin@admin.com

# [Email Server]
mailer_provider=smtp
mailer_sender=consensushongkong@gmail.com
mailer_options.address=smtp.gmail.com
mailer_options.port=587
mailer_options.domain=consensushk.com
mailer_options.user_name=consensushongkong@gmail.com
mailer_options.password=[password]
mailer_options.authentication=plain
mailer_options.enable_starttls_auto=true
# [Upload Config]
# can be  upyun/aliyun/file
# http://gethomeland.com/docs/configuration/upload/
upload_provider=aliyun
upload_access_id=[id]
upload_access_secret=[secret]
upload_bucket=[bucket]
upload_aliyun_internal=false
upload_aliyun_area=cn-hongkong
upload_url=https://[bucket].oss-cn-hongkong.aliyuncs.com
```
Before running these commands, add `%LOCALAPPDATA%\Google\ct4j-cloud-sdk\539.0.0\google-cloud-sdk\bin` to your path environment variable.

---

Login

`gcloud auth login`

List projects

`gcloud projects list`

Set project

`gcloud config set project bloviate`

Fix IAM permissions (service account does not have access to the bucket)

`gcloud projects add-iam-policy-binding [PROJECT-ID] --member="serviceAccount:[PROJECT-ID]@appspot.gserviceaccount.com" --role="roles/storage.admin"`

`gcloud projects add-iam-policy-binding [PROJECT-ID] --member="serviceAccount:[PROJECT-ID]@appspot.gserviceaccount.com" --role="roles/appengine.appAdmin"`  

Logout

`gcloud auth revoke --all`
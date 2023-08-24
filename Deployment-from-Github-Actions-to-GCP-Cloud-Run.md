1. Set PROJECT_ID env var:
### export PROJECT_ID="..."
2. Add Service Account / Provider to the new repo secrets:
gcloud iam workload-identity-pools providers describe "my-provider" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --workload-identity-pool="my-pool" \
  --format="value(name)"
3. Set WORKLOAD_IDENTITY_POOL_ID env var:
gcloud iam workload-identity-pools describe "my-pool" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --format="value(name)"
export WORKLOAD_IDENTITY_POOL_ID="..."
4. Binding:
gcloud iam service-accounts add-iam-policy-binding "MY_SERVICE_ACCOUNT@${PROJECT_ID}.iam.gserviceaccount.com" \
  --project="${PROJECT_ID}" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/${WORKLOAD_IDENTITY_POOL_ID}/attribute.repository/${REPO}"
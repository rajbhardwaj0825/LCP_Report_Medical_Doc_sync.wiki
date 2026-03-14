# Runbooks

Common operational issues and troubleshooting.

---

## Port already in use

**Fix:** Stop the process occupying the port.

```bash
# Find the process using the port
lsof -i :<port>
# Kill the process
kill -9 <pid>
```

---

## SharePoint authentication failure

**Fix:** Verify credentials and environment variables.

- Confirm that SharePoint client ID and secret are set correctly.
- Check token expiration and refresh logic.

---

## S3 upload failure

**Fix:** Check IAM permissions and bucket configuration.

- Verify the IAM role/user has `s3:PutObject` permission on the target bucket.
- Confirm the bucket name and region are correct in the environment configuration.

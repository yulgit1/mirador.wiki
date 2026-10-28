10/28/2026 in github stitching branch

deploy/deploy.sh test --skip-tests

TODO 10/28/2026 - deploy a prod instance

app\
https://d1h8e3tckp4kjy.cloudfront.net/demo/stitching.html

s3 upload password\
aws secretsmanager get-secret-value --secret-id mirador-demo-test/upload-password --query SecretString --output text

example of stitching\
https://d1h8e3tckp4kjy.cloudfront.net/demo/layers-open.html?manifest=https://chit-iiif.s3.us-east-1.amazonaws.com/manifests/uploads/hadleigh_upload_test.json

---
noteID: 6c33a4c5-6b85-4a46-b619-f8a80837710a
---

- [ ] Websockets
	- [ ] Implementing websockets
	- [ ] Scaling it with redis
	- [ ] Connecting go project with DB
		- [ ] postgres
		- [ ] sqlite
	- [ ] Elastic search
		- [ ] Implementing elastic search for searching through stored messages
	- [ ] Github workflows to deploy the project
	- [ ] Authentication and user management
		- [ ] OAuth
		- [ ] RBAC
		- [ ] ABAC


- [ ] Video upload service
	- [ ] Image upload
		- [x] normal image upload
		- [x] Normal upload -> chunk in backend
		- [ ] Chunk upload from frontend -> combine chunk in backend while saving
		- [x] upload to S3
		- [x] Presigned upload to s3

	- [ ] Video upload
		- [ ] Chunk upload from frontend -> store chunks in backend -> serve chunks from backend
		- [ ] upload to s3
		- [ ] chunks upload to s3 
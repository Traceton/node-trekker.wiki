# Install and setup node-trekker

### Navigate to your desired directory
`npm init Your-App-Name-Here`

### Install dotenv, express, and mongoose. 
`npm install dotenv express mongoose`

### Install node-trekker as a development dependency 
`npm install node-trekker -D`

### Open your package.json file, and insert the node trekker script below your other scripts
`"node-trekker": "node node_modules/node-trekker/index.js"`

## ❗  If you plan on using node-trekker to generate routes with Images or files, follow additional steps below ❗ 

### Install multer and multer-grid-fs 
`npm install multer multer-gridfs-storage`



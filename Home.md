An example usage, uses express but is totally not required. Has then 2 options in browser, /save and /show

    var express = require('express');
    var royalts = require('royalts');
    var router = express.Router();
    var http = require('http');
    router.get('/save', function(req, res) {
        // Create root document
        royalts.object('', 'YourDocumentName', 'RoyalDocument', function (rootObj, rootId) {
            // Create folder (this is where you loop your mongo or whatever)
            royalts.object(rootId, 'Appname', 'RoyalFolder', function (folderObj, folderId) {
                // glue together
                rootObj.KeyValuePairs = rootObj.KeyValuePairs.concat(folderObj.KeyValuePairs);
                // Create ssh items (also loop through)
                royalts.object(folderId,'bli.something.com','RoyalSSHConnection', function (sshObj) { // no need for sshId
                    // glue together
                    rootObj.KeyValuePairs = rootObj.KeyValuePairs.concat(sshObj.KeyValuePairs);
                });
                royalts.object(folderId,'bla.something.com','RoyalSSHConnection', function (sshObj) { // no need for sshId
                    // glue together
                    rootObj.KeyValuePairs = rootObj.KeyValuePairs.concat(sshObj.KeyValuePairs);
                });
            });
            res.send(royalts.savegenerate(rootObj,res,'Trial-royal-document'));
        });
    });
    
    router.get('/show', function(req, res) {
        // Create root document
        royalts.object('', 'YourDocumentName', 'RoyalDocument', function (rootObj, rootId) {
            // Create folder (this is where you loop your mongo or whatever)
            royalts.object(rootId, 'Appname', 'RoyalFolder', function (folderObj, folderId) {
                // glue together
                rootObj.KeyValuePairs = rootObj.KeyValuePairs.concat(folderObj.KeyValuePairs);
                // Create ssh items (also loop through)
                royalts.object(folderId,'bli.something.com','RoyalSSHConnection', function (sshObj) { // no need for sshId
                    // glue together
                    rootObj.KeyValuePairs = rootObj.KeyValuePairs.concat(sshObj.KeyValuePairs);
                });
                royalts.object(folderId,'bla.something.com','RoyalSSHConnection', function (sshObj) { // no need for sshId
                    // glue together
                    rootObj.KeyValuePairs = rootObj.KeyValuePairs.concat(sshObj.KeyValuePairs);
                });
            });
            res.send(royalts.generate(rootObj));
        });
    });
    
    module.exports = router;
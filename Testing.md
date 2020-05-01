Testing is currently done in a very ad-hoc manner and can involve things like loading the code onto the actual ESP32 and running through some scenarios, or can involve interfacing with certain Firestore APIs.

This page outlines some key scenarios to validate and current workflow.

## Firestore Validation

To work with Firestore you must generate an authentication token. In the [admin](https://github.com/modesurvey/admin) repo you can find the `generate_fs_token.py` script, which will authenticate with firestore given a credentials file. This credentials file is not in any public repo for obvious reasons. A postman workspace also has to be imported. Please contact the project organizers for this information if needed.

The result of `generate_fs_token.py` will have to inserted into the Postman environment for requests to properly authenticate.

## ESP32 Validation

Any validation will have to do the following:

1). Plug in the device.
2). Connect to the local network and deploy device to test data stream.
3). Go to firestore console and sort events on this stream in ascending order and validate that all buttons are able to be pressed and sent.
# DHRFIDReader
## Location
`deepharbor/code/workers/DHRFIDReader`
## Purpose
This is a stand-alone program that adds and removes 125khz tags to the RFID board [like this](https://www.amazon.com/UHPPOTE-Wiegand-Network-Transformer-Recognized/dp/B00VBRV168/ref=sr_1_10?crid=1YI6MJ4RWL6IA&dib=eyJ2IjoiMSJ9.mEp8Fdm6WsaDx3xX_gehBMJWmA1aJn54zHc-f_8Km_p2XTKxgGxjtpQqdXC8IMXenSwFrO3m0CtRNeK4Biy_oMra3RrBS1CLTqdRR2Hbw7K9PyggQGGYnNEq9NiBUgm_L_5tNvceayk8rI7b-XnRoaWUo0J18ldRwK-N5iCEwlN2-tJGgNqC5kfIqDqkx2LLfN14Y8dkcJBKjxFMk0o8qF88H0S2Smm2Y2jwLEPW6B0.JodzUbsROf-22cIeBwey97PuG9w9N8PXe7JT2XQ2uwY&dib_tag=se&keywords=uhppote%2Brfid%2Bboard&qid=1771718632&sprefix=uhppote%2Brfid%2Bboard%2Caps%2C184&sr=8-10&th=1). It uses the [uhppoted](https://github.com/uhppoted/uhppoted-lib-python/tree/main) to add and remove tags.
### Why a separate program? Why can't `DH2RFID` do this?
The reason for the bifurcation of tag responsibilities between `DH2RFID` and `DHRFIDReader` is necessary because `DH2RFID` is on the `DHNetwork` which prevents access to local network resources. `DHRFIDReader` is thus a compromise to allow local functionality (i.e. access the RFID board) while still being part of the Deep Harbor infrastructure.
#### How?
Both `DHRFIDReader` and `DH2RFID` share a private Docker volume, `/app/shared`, that is used to communicate between the two containers. The logic is found in the `process_queue()` function in `main.py`, but to wit, `DHRIDReader` watches the directory for "messages" in the form of files ending in `.json`. When a `json` file is seen, it is immediately moved to another directory ("`processing`") for reading. The json payload is parsed for the operation to be be performed along with any additional data (e.g. the tag number). 

Responses are sent back via the same channel in the `RESPONSE_DIR` where the file is created and then renamed to include the `.json` suffix. The reason for this is because `DH2RIFD` is _also_ listening for messages (i.e. status messages) and the delay of creating the file, writing its contents, and closing it, could potentially cause `DH2RFID` to read an incomplete file. Because file renames are [an atomic operation](https://man7.org/linux/man-pages/man2/rename.2.html), the file "appears" to `DHRFID` as a complete message/file to be processed.

## Operations Performed
There are four major functions this program performs on the board:
* Add a tag
* Remove a tag
* Set the date and time of the clock on the board
* Get the date and time of the clock on the board

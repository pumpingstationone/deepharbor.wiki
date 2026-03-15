# DHRFIDReader
## Location
`deepharbor/code/workers/DHRFIDReader`
## Purpose
This is a stand-alone program that adds and removes 125khz tags to the RFID board [like this](https://www.amazon.com/UHPPOTE-Wiegand-Network-Transformer-Recognized/dp/B00VBRV168/ref=sr_1_10?crid=1YI6MJ4RWL6IA&dib=eyJ2IjoiMSJ9.mEp8Fdm6WsaDx3xX_gehBMJWmA1aJn54zHc-f_8Km_p2XTKxgGxjtpQqdXC8IMXenSwFrO3m0CtRNeK4Biy_oMra3RrBS1CLTqdRR2Hbw7K9PyggQGGYnNEq9NiBUgm_L_5tNvceayk8rI7b-XnRoaWUo0J18ldRwK-N5iCEwlN2-tJGgNqC5kfIqDqkx2LLfN14Y8dkcJBKjxFMk0o8qF88H0S2Smm2Y2jwLEPW6B0.JodzUbsROf-22cIeBwey97PuG9w9N8PXe7JT2XQ2uwY&dib_tag=se&keywords=uhppote%2Brfid%2Bboard&qid=1771718632&sprefix=uhppote%2Brfid%2Bboard%2Caps%2C184&sr=8-10&th=1). It uses the [uhppoted](https://github.com/uhppoted/uhppoted-lib-python/tree/main) to listen on door events and record them in the database in the `member_access_log` table. 

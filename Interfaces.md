Interfaces
----------

####Mobile App####

There are two flows for how data moves between the mobile app and the website.

1. Question(s) are sent via the website to mobile app users to inquire about a specific topic (such as 'do you use public transportation to get to work each day?').  App users are presented with the question(s) and can choose to respond to them via radio button, and/or including a media response (text, audio, video, picture) to the question.
2. Mobile app users send feedback about a topic to the website without prompt.  Media (text, audio, video, picture) is sent to the website without any prompt.

The mobile app will poll (once a day or less) the website for available questions to present to the user.  Here is what the response from that polling will look like:


    {
        "question_available": true,
        "question_id": "0123456789ABCDEF",
        "question_utc_date_time": "2014-05-13 11:43:78",
        "question_texts": [
            {
                "question_language_id": 1,
                "question_text": "Do you use public transportation to get to work each day?"
            },
            {
                "question_language_id": 2,
                "question_text": "¿Utiliza el transporte público para ir a trabajar todos los días?"
            }
        ],
        "question_type": 0,
        "answer_values": [
            {
                "answer_text": "Yes",
                "answer_value": "Yes",
                "answer_meta": {}
            },
            {
                "answer_text": "No",
                "answer_value": "No",
                "answer_meta": {}
            },
            {
                "answer_text": "Not every day, but sometimes",
                "answer_value": "Not every day",
                "answer_meta": {}
            },
        ],
        "allowed_media": [
            "text",
            "video",
            "audio",
            "image"
        ],
        
    }

Once the mobile app has received this information, it can send a response back to the website.  Note that the interface from the mobile app to the website is identical for both flow 1 and flow 2.  Here is what a response looks like:

    {
        "response_to_question": true,
        "question_id": "0123456789ABCDEF",
        "question_answer": {
            "answer_text": "Yes",
            "answer_value": "Yes",
            "answer_meta": {}
        }
        "post_utc_date_time": "2014-05-13 18:22:07",
        "post_language_code": 1,
        "media": {
            "text": {
                "text_value": "It's cheap, and it's just a 5 minute ride ... why wouldn't I!?"
            },
            "video": {
                "video_id": ""
            },
            "audio": {
                "audio_id": ""
            },
            "image": {
                "image_id": "98765F4E3D2C1B0A"
            }
        }
    }
Here are the different parts of the database:

    Assignment
        can be pushed by Moderators/Subscribers

    Post
        May be associated with an Assignemnt, or not
        will have at least one media element

    Media
        Audio
        Video
        Picture
        Text

    users
        name
        id

Here are example responses/translations:    

ASSIGNMENT RESPONSE

    {
        assignmentid : '',
        publishdate : '',
        expiredate : '',
        question: [
            {
                'languagecode': 'en',
                questiontext : ''
                questiontype : ''
                answere0 : '',
                answere1 : '',
                answere2 : '',
                answere3 : '',
                answere4 : '',
                answere5 : '',
                answere6 : '',
                answere7 : '',
                answere8 : '',
                answere9 : '',
            },
            
            - or -
            
            {
                'languagecode': 'es',
                questiontext : ''
                questiontype : ''
                answere0 : '',
                answere1 : '',
                answere2 : '',
                answere3 : '',
                answere4 : '',
                answere5 : '',
                answere6 : '',
                answere7 : '',
                answere8 : '',
                answere9 : '',
            },

            - etc -
        
        ],
    }


MEDIA UPLOAD

HTTP POST with the following fields:

    mediafile, type: file
    clientid, type: text
    mediatype, type: text
        where valid mediatypes are: 'text', 'audio', 'video', 'image'
    
    
HTTP POST Response JSON:
    {
        "mediaid": "72a93e71-5caf-49c8-80f6-7b3b91e2b5c8",
        "success": true
    }




USER POST

    {
        useruuid : '',
        assingmentid : '',
        postdatetime : '',
        languagecode : '',
        lat : '',
        lng : '',
        mediaids : {
            '',
            '',
            '',
            '',
            '',
        }
    }



Here is the proposed listing of database tables for the yellr database:

    assignments
        assignmentid
        userid
        publishdate
        expiredate
        fencegeojson
        
    questionassignments
        questionassignmentid
        assignemntid
        questionid
       
    languages
        languageid
        languagecode
        languagename
        
    questions
        questionid
        languageid
        questiontext
        questiontype
        answere0
        answere1
        answere2
        answere3
        answere4
        answere5
        answere6
        answere7
        answere8
        answere9
        
    posts
        postid
        userid
        assignmentid
        postdatetime
        languageid
        reported
        lat
        lng
        
    postmediaobjects
        postmediaobjectid
        postid
        mediaobjectid

    mediatypes
        mediatypeid
        mediatype
        mediatypedescription

    mediaobjects
        mediaobjectid
        mediatypeid
        mediafilename
        mediacaption
        mediatext

    clientlogs
        clientlogid
        userid
        eventdatetime
        eventtype

    usertypes
        usertypeid
        usertypedescription
        usertypevalue
        
    users
        userid
        usertypeid
        verified
        uniqueid
        firstname
        lastname
        email
        passsalt
        passhash
        
    collectionposts
        collectionpostid
        collectionid
        postid
        
    collections
        collectionid
        userid
        collectiondatetime
        collectionname
        collectiondescription
        
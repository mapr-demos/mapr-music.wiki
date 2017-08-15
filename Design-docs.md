# Database Design
Currently, there are three core entities: [Release](#release), [Artist](#artist) and [User](#user).

## Release
Release document has the following structure:
```json
{
    "_id": "",
    "name": "",
    "artist_list": [ // Issue with queries.
                    // Can't we query artist and access it's list of releases?
        { 
            "artist_name": "",
            "artist_id": ""
        },
        ...
    ],
    "cover_image_url": "",
    "images_urls": [ "", "" ],
    "catalog_numbers": [
        {
            "label_name": "",
            "label_id": "",
            "catalog_num": ""
        },
        ...
    ],
    "format": "",
    "country": "",
    "released_date": {"$dateDay":"yyyy-mm-dd"},
    "genre": "",
    "style": "",
    "track_list": [
        {
            "name": "",
            "position": ,
            "duration": ,
            "artist_list": [
                {
                    "artist_name": "",
                    "artist_id": ""
                },
                ...
            ]
        },
        {
            "name": "",
            "position": ,
            "duration": ,
            "artist_list": [
                {
                    "artist_name": "",
                    "artist_id": ""
                },
                ...
            ]
        }
    ],

    "barcode": "",
    "status": "",
    "packaging": "",
    "language": "",
    "script": "",
    "MBID": "",
    "reviews" : [ 
        {
            "username": "",
            "user_id": "",
            "date": "",
            "content": ""
        }, 
        ...
    ]
}
```
## Artist
Artist document has the following structure:

```json
{
    "_id": "",
    "name": "",
    "profile_image_url": "",
    "images_urls": [ "", "" ],
    "type": "",
    "gender": "", 
    "area": "",
    "begin_date": {"$dateDay":"yyyy-mm-dd"},
    "end_date": {"$dateDay":"yyyy-mm-dd"},
    "IPI": "",
    "ISNI": "",
    "MBID": "",
    "disambiguation_comment": "",
    "releases": [
        {
            "release_id": "",
            "release_cover_url": "",
            "release_name": "",
            "release_label": "",
            "release_date": ""
        },
        ...
    ]
}

```

## User
User document has the following structure:
```json
{
    "_id": "",
    "user_name": "",
    "email": "",
    "joined_date": {"$dateDay":"yyyy-mm-dd"},
    ...
}
```

    Albums: 
        Get Album:
        (done)	GET /albums/{id}
                Role: Unathorized User +
                Body:{}
                Response: 
                {
                  
                    "id": "",
                    "name": "",
                    "release": "",
                    "type": "", 
                    "streams": ""
                
                    "artist": {
                        
                        "id": "",
                        "name": "",
                        "bio": "",  
                    
                        "image": {
                            "type": "",
                            "filename": "",
                        },
                        "followers": {
                            "total": "",
                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                        }
                    }
                    "image": {
                        "type": "",
                        "filename": ""
                    },
                    "tracks": [
                        {
                            
                            "id": "",
                            "name": "",
                            "streams": "",
                            "genre": "",
                            "duration": "",
                            "genius": "",                  
                        
                            "audio": {
                                "filename": ""
                            },
                            "artists": [
                                {
                                    
                                    "id": "",
                                    "name": "",
                                    "bio": "",  
                                    
                                    "image": {
                                        "type": "",
                                        "filename": "",
                                    },
                                    "followers": {
                                        "total": "",
                                        "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                    }
                                },
                            ]
                        }
                    ] 
                }


        Create Album:
        (!done) POST /albums
                Role: Artist +
                Body: {
                    "name": "",
                    "tracks": [
                        {
                            "name": "",
                            "genre": "",
                            "duration": "",
                            "genius": "",
                        
                            "audio": {   //TODO
                                "filename": ""
                            },
                            "artists": [
                                "id": ""
                            ]
                        }
                    ]                
                }               
                Response: {
                    "id": ""
                }
        Update Album:
        (!done)	PUT /albums/{id}
                Role: artist owner +
                Body: {
                    "name": "",
                    "tracks": [
                        {
                            "name": "",
                            "genre": "",
                            "duration": "",
                            "genius": "",
                            
                            "audio": {   //TODO
                                "filename": ""
                            },
                            "artists": [
                                "id": ""
                            ]
                        }
                    ]                
                }  
        Delete Album:
        (done)	DELETE /albums/{id}
                Role: Artist owner +
                Body:{}
                Response:{}
        Get several Albums:
        (done)	GET /albums?ids={1,2,...,k}
            Role: Unathorized User +
            Body: {}
            Response: 
                    [
                        {
                            
                            "id": "",
                            "name": "",
                            "release": "",
                            "type": "",
                            "streams": "" 
                        
                            "artist": {
                                
                                "id": "",
                                "name": "",
                                "bio": "",  
                            
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                                "followers": {
                                    "total": "",
                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                }
                            }
                            "image": {
                                "type": "",
                                "filename": ""
                            },
                            "tracks": [
                                {
                                    "id": "",
                                    "name": "",
                                    "streams": "",
                                    "genre": "",
                                    "duration": "",
                                    "genius": "",                  
                                    
                                    "audio": {
                                        "filename": ""
                                    },
                                    "artists": [
                                        {                                        
                                            "id": "",
                                            "name": "",
                                            "bio": "",  
                                          
                                            "image": {
                                                "type": "",
                                                "filename": "",
                                            },
                                            "followers": {
                                                "total": "",
                                                "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                            }
                                        },
                                    ]
                                }
                            ]
                        }
                    ]
                
        Get Album Tracks:
        (done)	GET /albums/{id}/tracks?limit={20}&offset={0}
                Role: Unathorized User +
                Body: {}
                Response: {
                    
                    "id": "",
                    "name": "",
                    "release": "",
                    "type": "", 
                    "streams": "",
                    
                    "artist": {
                        "id": "",
                        "name": "",
                        "bio": "",  
                        "image": {
                            "type": "",
                            "filename": "",
                        },
                        "followers": {
                            "total": "",
                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                        }
                    }
                    "image": {
                        "type": "",
                        "filename": ""
                    },
                    "tracks": [
                        {
                            "id": "",
                            "name": "",
                            "streams": "",
                            "genre": "",
                            "duration": "",
                            "genius": "",                  
                           
                            "audio": {
                                "filename": ""
                            },
                            "artists": [
                                {
                                    "id": "",
                                    "name": "",
                                    "bio": "",  
                                    "image": {
                                        "type": "",
                                        "filename": "",
                                    },
                                    "followers": {
                                        "total": "",
                                        "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                    }
                                },
                            ]
                        }
                    ]
                }
        Get new Album releases:
        (done)	GET /albums/new-releases?limit={20}&offset={0}
                Role: Unathorized User +
                Body: {}
                Response: 
                    [
                        {
                            "id": "",
                            "name": "",
                            "release": "",
                            "type": "", 
                            "streams": ""
                        
                            "artist": {
                               
                                "id": "",
                                "name": "",
                                "bio": "",  
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                                "followers": {
                                    "total": "",
                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                }
                            }
                            "image": {
                                "type": "",
                                "filename": ""
                            },
                            "tracks": [
                                {
                                    "id": "",
                                    "name": "",
                                    "streams": "",
                                    "genre": "",
                                    "duration": "",
                                    "genius": "",                  
                               
                                    "audio": {
                                        "filename": ""
                                    },
                                    "artists": [
                                        {
                                            
                                            "id": "",
                                            "name": "",
                                            "bio": "",  
                                        
                                            "image": {
                                                "type": "",
                                                "filename": "",
                                            },
                                            "followers": {
                                                "total": "",
                                                "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                            }
                                        },
                                    ]
                                }
                            ]
                        }
                    ]
                
                

        Get Album "streams":
        (done)    GET /albums/{id}/"streams"?limit={20}&offset={0}
                Role: Artist owner +
                Body: {}
                Response: {
                    "artist": {
                        "id": "",
                        "name": "",
                        "bio": "",  
                        "image": {
                            "type": "",
                            "filename": "",
                        },
                        "followers": {
                            "total": "",
                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                        }
                    }
                    "streams": [
                        {
                          
                            "id": "",
                            "date": "",
                            
                            "listener": {
                                info:{
                                    "id": "",
                                    "nickname": "",
                                },
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                            }         
                            "track": {
                                
                                "id": "",
                                "name": "",
                                "streams": "",
                                "genre": "",
                                "duration": "",
                                "genius": "",                  
                            
                                "audio": {
                                    "filename": ""
                                },
                                "artists": [
                                    {
                                        
                                        "id": "",
                                        "name": "",
                                        "bio": "",  
                                        
                                        "image": {
                                            "type": "",
                                            "filename": "",
                                        },
                                        "followers": {
                                            "total": "",
                                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                        }
                                    },
                                ]
                            }
                        }
                    ]
                }


    Users:
        User:
            Create (Register) User:
            (done)	POST /users
                    Role: Unathorized User
                    Body: 
                    {
                        "nickname": "",
                        "email": "",
                        passhash: "",
                        details: {
                            "lastname": "",
                            "firstname": "",
                            "middlename": "",
                            "phone": "",
                            "address": "",
                            "registration_date": ""
                        },

                        "image": {
                            "type": "",
                            "filename": "",
                        }
                    } 
                    Response: {
                        "id": ""
                    }

            Get User's profile:
            (done)	GET /users/{id}
                    Role: Admin only
                    Body:{}
                    Response:
                    {
              
                        "id": "",
                        "nickname": "",
                        "email": "",
                        details: {
                            "lastname": "",
                            "firstname": "",
                            "middlename": "",
                            "phone": "",
                            "address": "",
                            "registration_date": ""
                        },
                        role: "",
                    
                        "image": {
                            "type": "",
                            "filename": "",
                        }
                    } 

                    Role: Unathorized User +
                    Body:{}
                    Response:
                    {
                        "id": "",
                        "nickname": "",

                        "image": {
                            "type": "",
                            "filename": "",
                        },
                    }

            Update User:
            (done)	PUT /users/{id}
                    Role: User owner +
                    Body: 
                    {
                     
                        "nickname": "",
                        "email": "",
                        details: {
                            "lastname": "",
                            "firstname": "",
                            "middlename": "",
                            "phone": "",
                            "address": "",
                            "registration_date": ""
                        },
                      
                        "image": {
                            "type": "",
                            "filename": "",
                        }
                    } 
                    Response: {}

            Delete User:
            (done)	DELETE /users/{id}
                    Role: User owner +
                    Body: {}
                    Response: {}
            Get User's Playlists:
            (done)	GET /users/{id}/playlists?limit={20}&offset={0}	
                    Role: Unathorized User
                    Body: {}
                    Response: 
                    {
                  
                        "id": "",
                        "name": "",
                        "release": "",
                       
                        "owner": {
                           
                            "id": "",
                            "nickname": "",
                            
                            "image": {
                                "type": "",
                                "filename": "",
                            },
                        },
                        "followers": {
                            "get-url": "",
                            "total": 0
                        },
                        "tracks": [
                            {
                                "id": "",
                                "name": "",
                                "streams": "",
                                "genre": "",
                                "duration": "",
                                "genius": "",                  
                                
                                "audio": {
                                    "filename": ""
                                },
                                "artists": [
                                    {
                                        
                                        "id": "",
                                        "name": "",
                                        "bio": "",  
                                        
                                        "image": {
                                            "type": "",
                                            "filename": "",
                                        },
                                        "followers": {
                                            "total": "",
                                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                        }
                                    },
                                ]
                            }
                        ],
                        "image": {
                            "type": "",
                            "filename": "",
                        },
                    }
            Create User's Playlist:
            (done)	POST /users/{id}/playlists
                    Role: User owner +
                    Body: {
                        "name": "",
                        "image": {
                            "type": "",
                            "filename": "",
                        },
                    }
                    Response: {
                        "id": ""
                    }

            
            Get Several Request:
            (done)    GET /users/requests?limit={20}&offset={0}&"status"={accepted|declined|processing}
                    Role: User owner & admin
                    Body: {}
                    Response: 
                        [
                            {
                            
                                "id": "",
                                "name": "",
                                "bio": "",
                                "time": "", 
                                "status": "",                                              
                               
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                                "user": {
                                   
                                    "id": "",
                                    "nickname": "",
                                    "email": "",
                                    details: {
                                        "lastname": "",
                                        "firstname": "",
                                        "middlename": "",
                                        "phone": "",
                                        "address": "",
                                        "registration_date": ""
                                    },

                                    
                                    "image": {
                                        "type": "",
                                        "filename": "",
                                    }
                                }
                            }
                        ]
                    
            Get Request:
            (done)    GET /users/requests/{id}
                    Role: User owner & Admin
                    Body: {}
                    Response: {
                            "id": "",
                            "name": "",
                            "bio": "",
                            "time": "", 
                            "status": "",                                              
                        
                        "image": {
                            "type": "",
                            "filename": "",
                        },
                        "user": {

                                "id": "",
                                "nickname": "",
                                "email": "",
                                details: {
                                    "lastname": "",
                                    "firstname": "",
                                    "middlename": "",
                                    "phone": "",
                                    "address": "",
                                    "registration_date": ""
                                },
                    
                            
                            "image": {
                                "type": "",
                                "filename": "",
                            }
                        }
                    }

            Answer Request:
            (done)    POST /users/requests/{id}/managing
                    Role: Admin
                    Body: {
                        "answer": '{accept/decline}'
                    }
                    Response: {}

        Current User:
            Get User's profile:
            (done)	GET /me
                    Role: User
                    Body:{}
                    Response:
                    {
                        "id": "",
                        "nickname": "",
                        "email": "",
                        details: {
                            "lastname": "",
                            "firstname": "",
                            "middlename": "",
                            "phone": "",
                            "address": "",
                            "registration_date": ""
                        },
                        role: "",

                        "image": {
                            "type": "",
                            "filename": "",
                        }
                    } 

            Get User's top "artists":
            (done)	GET /me/top/"artists"
                    Role: User owner
                    Body: {}
                    Response: 
                        [
                            {
                          
                                "id": "",
                                "name": "",
                                "bio": "",  
                                    
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                                "followers": {
                                    "total": "",
                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                }
                            }
                        ]
                
            Get User's top "tracks":
            (done)	GET /me/top/tracks
                    Role: User owner +
                    Body: {}
                    Response: 
                        [
                            {
                              
                                    "id": "",
                                    "name": "",
                                    "streams": "",
                                    "genre": "",
                                    "duration": "",
                                    "genius": "",
                               
                                "audio": {
                                    "filename": ""
                                },
                                "artists": [
                                    {
                                        
                                        "id": "",
                                        "name": "",
                                        "bio": "",  
                                        
                                        "image": {
                                            "type": "",
                                            "filename": "",
                                        },
                                        "followers": {
                                            "total": "",
                                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                        }
                                    },
                                ]
                                "album": {
                                    
                                    "id": "",
                                    "name": "",
                                    "release": "",
                                    "type": "", 
                                    "streams": "",
                                    
                                    "artist": {

                                        "id": "",
                                        "name": "",
                                        "bio": "",  
                                       
                                        "image": {
                                            "type": "",
                                            "filename": "",
                                        },
                                        "followers": {
                                            "total": "",
                                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                        }
                                    }
                                    "image": {
                                        "type": "",
                                        "filename": ""
                                    },
                                }

                            }
                        ]
                    

            Get User's saved Albums:
            (done)	GET /me/albums?limit={20}&offset={0}
                    Role: User owner +
                    Body: {}
                    Response: 
                        [
                            {

                                "id": "",
                                "name": "",
                                "release": "",
                                "type": "",
                                "streams": "" 

                                "artist": {

                                    "id": "",
                                    "name": "",
                                    "bio": "",  

                                    "image": {
                                        "type": "",
                                        "filename": "",
                                    },
                                    "followers": {
                                        "total": "",
                                        "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                    }
                                }
                                "image": {
                                    "type": "",
                                    "filename": ""
                                },
                                "tracks": [
                                    {
                                            "id": "",
                                            "name": "",
                                            "streams": "",
                                            "genre": "",
                                            "duration": "",
                                            "genius": "",                  
                                        "audio": {
                                            "filename": ""
                                        },
                                        "artists": [
                                            {

                                                "id": "",
                                                "name": "",
                                                "bio": "",  

                                                "image": {
                                                    "type": "",
                                                    "filename": "",
                                                },
                                                "followers": {
                                                    "total": "",
                                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                                }
                                            },
                                        ]
                                    }
                                ]
                            }
                        ]
                    

            Check User's saved Albums:
            (done)	GET /me/albums/contains?ids={1,2,...,k}
                    Role: User owner +
                    Body: {}
                    Response: [boolean, ...]
            Save Albums for User:
            (done)	PUT /me/albums?ids={1,2,...,k}
                    Role: User owner +
                    Body: {}
                    Response: {}
            Delete User's saved Albums:
            (done)	DELETE /me/albums&?ids={1,2,...,k}
                    Role: User owner 
                    Body: {}
                    Response: {}

            Get User's Playlists:
            (done)	GET /me/playlists?limit={20}&offset={0}
                    Role: Unathorized User +
                    Body: {}
                    Response: 
                        [
                            {
                                "id": "",
                                "name": "",
                                "release": "",
                                
                                "owner": {

                                        "id": "",
                                        "nickname": "",

                                    "image": {
                                        "type": "",
                                        "filename": "",
                                    },
                                },
                                "followers": {
                                    "get-url": "",
                                    "total": 0
                                },
                                "tracks": [
                                    {
                                        "id": "",
                                        "name": "",
                                        "streams": "",
                                        "genre": "",
                                        "duration": "",
                                        "genius": "",                  

                                        "audio": {
                                            "filename": ""
                                        },
                                        "artists": [
                                            {

                                                "id": "",
                                                "name": "",
                                                "bio": "",  
                                                
                                                "image": {
                                                    "type": "",
                                                    "filename": "",
                                                },
                                                "followers": {
                                                    "total": "",
                                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                                }
                                            },
                                        ]
                                    }
                                ],
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                            }
                        ]
                    

            Get User's Tracks:
            (done)	GET /me/tracks?limit={20}&offset={0}
                    Role: User owner +
                    Body: {}
                    Response: 
                        [
                            {
                                "id": "",
                                "name": "",
                                "streams": "",
                                "genre": "",
                                "duration": "",
                                "genius": "",

                                "audio": {
                                    "filename": ""
                                },
                                "artists": [
                                    {

                                        "id": "",
                                        "name": "",
                                        "bio": "",  

                                        "image": {
                                            "type": "",
                                            "filename": "",
                                        },
                                        "followers": {
                                            "total": "",
                                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                        }
                                    },
                                ]
                                "album": {
                                        "id": "",
                                        "name": "",
                                        "release": "",
                                        "type": "", 
                                        "streams": ""

                                    "artist": {

                                        "id": "",
                                        "name": "",
                                        "bio": "",  

                                        "image": {
                                            "type": "",
                                            "filename": "",
                                        },
                                        "followers": {
                                            "total": "",
                                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                        }
                                    }
                                    "image": {
                                        "type": "",
                                        "filename": ""
                                    },
                                }
                            }
                        ]
                    
            Save Tracks for User:
            (done)	PUT /me/tracks?ids={1,2,...,k}
                    Role: User owner +
                    Body: {}
                    Response: {}
                    
            Delete User's save Tracks:
            (done)	DELETE /me/tracks?ids={1,2,...,k}
                    Role: User owner 
                    Body: {}
                    Response: {}

            Check User's saved Tracks:
            (done)	GET /me/tracks/contains?ids={1,2,...,k}
                    Role: User owner +
                    Body: {}
                    Response: [boolean, ...]

            Get followed Artists:
            (done)	GET /me/following?limit={20}&offset={0}
                    Role: User owner +
                    Body: {}
                    Response: 
                        [
                            {
                                "id": "",
                                "name": "",
                                "bio": "",  
                                
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                                "followers": {
                                    "total": "",
                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                }
                            }
                        ]
                    
            Follow Artists:
            (done)	PUT /me/following?ids={1,2,...,k}
                Role: User owner +
                Body: {}
                Response: {}

            Unfollow Artists:
            (done)	DELETE /me/following?ids={1,2,...,k}
                    Role: User owner 
                    Body: {}
                    Response: {}
            Check User's follows Artists:
            (done)	GET /me/following/contains?ids={1,2,...,k}
                    Role: User owner +
                    Body: {}
                    Response: [boolean, ...] 

            Create Request:
            (done)    POST /me/become-artist
                    Role: User owner +
                    Body: 
                    {
                        "name": "",
                        "bio": "",                                           
                        
                        "image": {
                            "type": "",
                            "filename": "",
                        },
                        "user": {

                            "id": "",
                            "nickname": "",
                            "email": "",
                            details: {
                                "lastname": "",
                                "firstname": "",
                                "middlename": "",
                                "phone": "",
                                "address": "",
                                "registration_date": ""
                            },
                    
                          
                            "image": {
                                "type": "",
                                "filename": "",
                            }
                        }
                    }
                    Response: {}
            Get Request:
            (done)  GET /me/become-artist/{id}
                    Role: User owner +
                    Body: {}
                    Response: 
                    {

                        "id": "",
                        "name": "",
                        "bio": "",   
                        "status": "",                                        

                        "image": {
                            "type": "",
                            "filename": "",
                        },
                        "user": {
                           
                            "id": "",
                            "nickname": "",
                            "email": "",
                            details: {
                                "lastname": "",
                                "firstname": "",
                                "middlename": "",
                                "phone": "",
                                "address": "",
                                "registration_date": ""
                            },
                
                            
                            "image": {
                                "type": "",
                                "filename": "",
                            }
                        }
                    }
            Get Several Request:
            (done)    GET /me/become-artist?limit={20}&offset={0}&"status"={accepted|declined|processing}
                Role: User owner +
                    Body: {}
                    Response: 
                    [
                        {

                            "id": "",
                            "name": "",
                            "bio": "",  
                            "status": "",                                            

                            "image": {
                                "type": "",
                                "filename": "",
                            },
                            "user": {

                                "id": "",
                                "nickname": "",
                                "email": "",
                                details: {
                                    "lastname": "",
                                    "firstname": "",
                                    "middlename": "",
                                    "phone": "",
                                    "address": "",
                                    "registration_date": ""
                                },
                        
                            
                                "image": {
                                    "type": "",
                                    "filename": "",
                                }
                            }
                        }
                    ]
                    

            Get User Stream History:
            (done)   GET /me/"streams"?limit={20}&offset={0}
                    Role: User owner +
                    Body: {}
                    Response: 
                    {
                        "listener": {
                            
                            "id": "",
                            "nickname": "",
                         
                            "image": {
                                "type": "",
                                "filename": "",
                            },
                        },
                        "streams": [
                            {
                                "id": "",
                                "date": "", 
                                        
                                "track": {

                                    "id": "",
                                    "name": "",
                                    "streams": "",
                                    "genre": "",
                                    "duration": "",
                                    "genius": "",                  

                                    "audio": {
                                        "filename": ""
                                    },
                                    "artists": [
                                        {
                                            "id": "",
                                            "name": "",
                                            "bio": "",  

                                            "image": {
                                                "type": "",
                                                "filename": "",
                                            },
                                            "followers": {
                                                "total": "",
                                                "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                            }
                                        },
                                    ]
                                }
                            }
                        ]
                    }




    Artists:
        Get Artist:
        (done)	GET /"artists"/{id}
                Role: Unathorized User+
                Body:{}
                Response:
                {

                    "id": "",
                    "name": "",
                    "bio": "",  
                
                    "image": {
                        "type": "",
                        "filename": "",
                    },
                    "followers": {
                        "total": "",
                        "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                    }
                }

        Create Artist:
        (done)	POST /"artists"
                Role: Admin 
                Body: 
                {
          
                    "name": "",
                    "bio": "",  

                    "image": {
                        "type": "",
                        "filename": "",
                    },                
                }
                Response: {
                    "id": ""
                }

        Update Artist:
        (done)	PUT /"artists"/{id}
                Role: Artist owner + 
                Body: 
                {   
                    "name": "",
                    "bio": "",  
                    
                    "image": {
                        "type": "",
                        "filename": "",
                    },                
                }
                Response: {}
        Delete Artist:
        (done)	DELETE /"artists"/{id}
                Role: Artist owner + 
                Body: {}
                Response: {}
        Get several Artists:
        (done)	GET /"artists"?ids={1,2,...,k}
                Role: Unathorized User+
                Body:{}
                Response:
                [
                    {

                        "id": "",
                        "name": "",
                        "bio": "",  

                        "image": {
                            "type": "",
                            "filename": "",
                        },
                        "followers": {
                            "total": "",
                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                        }
                    }
                ]
                
        Get Artist's Albums: (по жанрам, например)
        (done)	GET /"artists"/{id}/albums?limit={20}&offset={0}&"type"=[album,single]
                Role: Unathorized User +
                Body: {}
                Response: 
                [
                    {

                        "id": "",
                        "name": "",
                        "release": "",
                        "type": "",
                        "streams": "" ,
                        
                        "artist": {
                            "id": "",
                            "name": "",
                            "bio": "",  
                            
                            "image": {
                                "type": "",
                                "filename": "",
                            },
                            "followers": {
                                "total": "",
                                "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                            }
                        }
                        "image": {
                            "type": "",
                            "filename": ""
                        },
                        "tracks": [
                            {
                                    "id": "",
                                    "name": "",
                                    "streams": "",
                                    "genre": "",
                                    "duration": "",
                                    "genius": "",                  
                                
                                "audio": {
                                    "filename": ""
                                },
                                "artists": [
                                    {
                                            "id": "",
                                            "name": "",
                                            "bio": "",  
                                        
                                        "image": {
                                            "type": "",
                                            "filename": "",
                                        },
                                        "followers": {
                                            "total": "",
                                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                        }
                                    },
                                ]
                            }
                        ]
                    }
                ]
            

        Get Artist's top Tracks:
        (done)	GET /"artists"/{id}/top-tracks?limit={20}&offset={0}
                Role: Unathorized User +
                Body: {}
                Response: 
                    [
                        {
                    
                            "id": "",
                            "name": "",
                            "streams": "",
                            "genre": "",
                            "duration": "",
                            "genius": "",
                        
                            "audio": {
                                "filename": ""
                            },
                            "artists": [
                                {
                                    "id": "",
                                    "name": "",
                                    "bio": "",  
                                    
                                    "image": {
                                        "type": "",
                                        "filename": "",
                                    },
                                    "followers": {
                                        "total": "",
                                        "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                    }
                                },
                            ]
                            "album": {
                     
                                "id": "",
                                "name": "",
                                "release": "",
                                "type": "", 
                                "streams": ""
                                
                                "artist": {
                                
                                    "id": "",
                                    "name": "",
                                    "bio": "",  
                                    
                                    "image": {
                                        "type": "",
                                        "filename": "",
                                    },
                                    "followers": {
                                        "total": "",
                                        "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                    }
                                }
                                "image": {
                                    "type": "",
                                    "filename": ""
                                },
                            }

                        }
                    ]
                


        Get Artist Streams:
        (done)    GET /"artists"/{id}/"streams"?limit={20}&offset={0}
                Role: Artist owner +
                Body: {}
                Response:  
                    [
                        {
                            "id": "",
                            "date": "",
                        
                            "listener": {
                                "id": "",
                                "nickname": "",
                            
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                            }
                                        
                            "track": {

                                "id": "",
                                "name": "",
                                "streams": "",
                                "genre": "",
                                "duration": "",
                                "genius": "",                  
                                
                                "audio": {
                                    "filename": ""
                                },
                                "artists": [
                                    {  
                                        "id": "",
                                        "name": "",
                                        "bio": "",  
                                        
                                        "image": {
                                            "type": "",
                                            "filename": "",
                                        },
                                        "followers": {
                                            "total": "",
                                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                        }
                                    },
                                ]
                            }
                        }
                    ]
                

        Get Artist Followers:
        (done)    GET /"artists"/{id}/followers?limit={20}&offset={0}
                Role: Artist owner +
                Body: {}
                Response: 
                    [
                        {
                            "id": "",
                            "nickname": "",
                        
                            "image": {
                                "type": "",
                                "filename": "",
                            }
                        } 
                    ]
                

    Genres:
        Get Genres:
        (done)	GET /genres
            Role: Unathorized User +
            Body: {}
            Response: 
                [
                    "name": "",
                ]
            


    Playlists:
        Get Playlist:
        (done)	GET /playlists/{id}
                Role: Unathorized User +
                Body:{}
                Response:
                {
                    
                    "id": "",
                    "name": "",
                    "release": "",
                
                    "owner": {
                        "id": "",
                        "nickname": "",
                        
                        "image": {
                            "type": "",
                            "filename": "",
                        },
                    },
                    "followers": {
                        "get-url": "",
                        "total": 0
                    },
                    "tracks": [
                        {
                            "id": "",
                            "name": "",
                            "streams": "",
                            "genre": "",
                            "duration": "",
                            "genius": "",                  
                        
                            "audio": {
                                "filename": ""
                            },
                            "artists": [
                                {

                                    "id": "",
                                    "name": "",
                                    "bio": "",  
                                    
                                    "image": {
                                        "type": "",
                                        "filename": "",
                                    },
                                    "followers": {
                                        "total": "",
                                        "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                    }
                                },
                            ]
                        }
                    ],
                    "image": {
                        "type": "",
                        "filename": "",
                    },
                }

        Update Playlist:
        (done)	PUT /playlists/{id}
                Role: User owner +
                Body: {
                    "name": "",
                    
                    "tracks": [
                        "id": ""
                    ],
                    "image": {
                        "type": "",
                        "filename": "",
                    },
                }
                Response: {}


        Get Playlist Tracks:
        (done)	GET /playlists/{id}/tracks
                Role: Unathorized User+
                Body:{}
                Response: 
                
                    [
                        "id": ""
                        "name": "",
                        "streams": "",
                        "genre": "",
                        "duration": "",
                        "genius": "",
                    
                        "audio": {
                            "filename": ""
                        },
                        "artists": [
                            {
                                "id": "",
                                "name": "",
                                "bio": "",  
                            
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                                "followers": {
                                    "total": "",
                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                }
                            },
                        ]
                        "album": {
                            
                            "id": "",
                            "name": "",
                            "release": "",
                            "type": "", 
                            "streams": ""
                            
                            "artist": {
                                "id": "",
                                "name": "",
                                "bio": "",  
                                
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                                "followers": {
                                    "total": "",
                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                }
                            }
                            "image": {
                                "type": "",
                                "filename": ""
                            },
                        }
                    ]
                  

        Update (add) Playlist Tracks:
        (done)	POST /playlists/{id}/tracks?ids={1, 2, ..., k}
                Role: User owner 
                Body: {}
                Response: {}


        Delete Playlist Tracks:
        (done)	DELETE /playlists/{id}/tracks?ids={1, 2, ..., k}
                Role: User owner 
                Body: {}
                Response: {} 
        Get Playlist Cover Image:
        (done)	GET /playlists/{id}/images
                Role: Unathorized User +
                Body: {}
                Response: {
                    [
                        "image": {
                            "type": "",
                            "filename": "",
                        }, 
                    ]
                }
        
        Follow Playlist:
        (done)	POST /playlists/{id}/followers
                Role: User
                Body: {}
                Response: {}

        Unfollow Playlist:
        (done)	DELETE /playlists/{id}/followers
                Role: User
                Body: {}
                Response: {}

        Check if Users follow Playlist:
        (done)  GET /playlists/{id}/followers/contains?ids={1,2,...,k}
                Role: User
                Body: {}
                Response: [boolean, ...]

        Get Playlist Streams:
        (done)    GET /playlists/{id}/"streams"?limit={20}&offset={0}
                Role: User owner
                Body: {}
                Response: 
                    [
                     
                        "id": "",
                        "date": "",
                        
                        "listener": {

                            "id": "",
                            "nickname": "",

                            "image": {
                                "type": "",
                                "filename": "",
                            },
                        }         
                        "track": {
                            "id": "",
                            "name": "",
                            "streams": "",
                            "genre": "",
                            "duration": "",
                            "genius": "",                  
                            
                            "audio": {
                                "filename": ""
                            },
                            "artists": [
                                {
                                    "id": "",
                                    "name": "",
                                    "bio": "",  
                                
                                    "image": {
                                        "type": "",
                                        "filename": "",
                                    },
                                    "followers": {
                                        "total": "",
                                        "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                    }
                                },
                            ],
                            "album": {

                                "id": "",
                                "name": "",
                                "release": "",
                                "type": "", 
                                "streams": "".
                                
                                "artist": {

                                    "id": "",
                                    "name": "",
                                    "bio": "",  
                                
                                    "image": {
                                        "type": "",
                                        "filename": "",
                                    },
                                    "followers": {
                                        "total": "",
                                        "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                    }
                                }
                                "image": {
                                    "type": "",
                                    "filename": ""
                                },
                            }
                        }
                    ]
                


    Search:
        Search for Item:
        (done)    GET /search?q={"name":Abc%"date":"mm-dd-yyyy"%"genre":rap}
    &"type"=["album","artist","playlist","track"]&limit={20}&offset={0}
            Role: Unathorized User +
            Body: {}
            Response: {
                albums: [
                    {
                        "id": "",
                        "name": "",
                        "release": "",
                        "type": "", 
                        "streams": ""
                        
                        "artist": {
                            "id": "",
                            "name": "",
                            "bio": "",  
                            "image": {
                                "type": "",
                                "filename": "",
                            },
                            "followers": {
                                "total": "",
                                "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                            }
                        }
                        "image": {
                            "type": "",
                            "filename": ""
                        },
                        "tracks": [
                            {

                                "id": "",
                                "name": "",
                                "streams": "",
                                "genre": "",
                                "duration": "",
                                "genius": "",                  
                                
                                "audio": {
                                    "filename": ""
                                },
                                "artists": [
                                    {

                                        "id": "",
                                        "name": "",
                                        "bio": "",  
                                        
                                        "image": {
                                            "type": "",
                                            "filename": "",
                                        },
                                        "followers": {
                                            "total": "",
                                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                        }
                                    },
                                ]
                            }
                        ] 
                    }
                ],
                "artists": [
                    {

                        "id": "",
                        "name": "",
                        "bio": "",  
                    
                        "image": {
                            "type": "",
                            "filename": "",
                        },
                        "followers": {
                            "total": "",
                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                        }
                    }
                ],
                "playlists": [
                    {

                        "id": "",
                        "name": "",
                        "release": "",
                        
                        "owner": {

                            "id": "",
                            "nickname": "",
                        
                            "image": {
                                "type": "",
                                "filename": "",
                            },
                        },
                        "followers": {
                            "get-url": "",
                            "total": 0
                        },
                        "tracks": [
                            {

                                "id": "",
                                "name": "",
                                "streams": "",
                                "genre": "",
                                "duration": "",
                                "genius": "",                  
                                
                                "audio": {
                                    "filename": ""
                                },
                                "artists": [
                                    {

                                        "id": "",
                                        "name": "",
                                        "bio": "",  
                                        
                                        "image": {
                                            "type": "",
                                            "filename": "",
                                        },
                                        "followers": {
                                            "total": "",
                                            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                        }
                                    },
                                ]
                            }
                        ],
                        "image": {
                            "type": "",
                            "filename": "",
                        },
                    }
                ],
                "tracks": [
                    {

                        "id": "",
                        "name": "",
                        "streams": "",
                        "genre": "",
                        "duration": "",
                        "genius": "",
                        
                        "audio": {
                            "filename": ""
                        },
                        "artists": [
                            {
                                "id": "",
                                "name": "",
                                "bio": "",  
                            
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                                "followers": {
                                    "total": "",
                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                }
                            },
                        ]
                        "album": {

                            "id": "",
                            "name": "",
                            "release": "",
                            "type": "", 
                            "streams": ""
                            
                            "artist": {

                                "id": "",
                                "name": "",
                                "bio": "",  
                                
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                                "followers": {
                                    "total": "",
                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                }
                            }
                            "image": {
                                "type": "",
                                "filename": ""
                            },
                        }
                    }
                ]
            }
        

    Tracks:
        Create Track:
        (done)	POST /tracks
                Role: Artist
                Body: {

                    "name": "",
                    "genre": "",
                    "duration": "",
                    "genius": "",
                    
                    "audio": {
                        "filename": ""
                    },
                    "artists": [
                        "id": "",
                    ],
                    "id": ""
                }
                Response: {
                    "id": ""
                }
        Get Track:
        (done)	GET /tracks/{id}
                Role: Unathorized User+
                Body:{}
                Response: 
                {

                    "id": "",
                    "name": "",
                    "streams": "",
                    "genre": "",
                    "duration": "",
                    "genius": "",
                
                    "audio": {
                        "filename": ""
                    },
                    "artists": [
                        {

                            "id": "",
                            "name": "",
                            "bio": "",  
                        
                            "image": {
                                "type": "",
                                "filename": "",
                            },
                            "followers": {
                                "total": "",
                                "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                            }
                        },
                    ]
                    "album": {

                        "id": "",
                        "name": "",
                        "release": "",
                        "type": "", 
                        "streams": ""
                        
                        "artist": {

                            "id": "",
                            "name": "",
                            "bio": "",  
                
                            "image": {
                                "type": "",
                                "filename": "",
                            },
                            "followers": {
                                "total": "",
                                "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                            }
                        }
                        "image": {
                            "type": "",
                            "filename": ""
                        },
                    }

                }
        Update Track:
        (done)	PUT /tracks/{id}
                Role: Artist owner
                Body: {

                    "name": "",
                    "genre": "",
                    "duration": "",
                    "genius": "",
                
                    "audio": {
                        "filename": ""
                    },
                    "artists": [
                        "id": "",
                    ],
                    "id": ""
                }
                Response: {
                    "id": ""
                }
        Delete Track:
        (done)	DELETE /tracks/{id}
                Role: Artist owner +
                Body: {}
                Response: {}
        Get several Tracks:
        (done)	GET /tracks?ids={1,2,...,k}
                Role: Unathorized User+
                Body:{}
                Response: 
                
                [

                    "id": ""
                    "name": "",
                    "streams": "",
                    "genre": "",
                    "duration": "",
                    "genius": "",

                    "audio": {
                        "filename": ""
                    },
                    "artists": [
                        {

                            "id": "",
                            "name": "",
                            "bio": "",  
                        
                            "image": {
                                "type": "",
                                "filename": "",
                            },
                            "followers": {
                                "total": "",
                                "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                            }
                        },
                    ],
                    "album": {
                
                        "id": "",
                            "name": "",
                            "release": "",
                            "type": "", 
                            "streams": ""
                        
                        "artist": {
                            
                            "id": "",
                            "name": "",
                            "bio": "",  
                        
                            "image": {
                                "type": "",
                                "filename": "",
                            },
                            "followers": {
                                "total": "",
                                "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                            }
                        }
                        "image": {
                            "type": "",
                            "filename": ""
                        },
                    }
                ]
                
        
        Get Track Streams:
        (done)    GET /tracks/{id}/"streams"?limit={20}&offset={0}
                Role: Artist owner +
                Body: {}
                Response: {
                    "track": {

                        "id": "",
                        "name": "",
                        "streams": "",
                        "genre": "",
                        "duration": "",
                        "genius": "",                  
                        
                        "audio": {
                            "filename": ""
                        },
                        "artists": [
                            {

                                "id": "",
                                "name": "",
                                "bio": "",  
                            
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                                "followers": {
                                    "total": "",
                                    "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
                                }
                            },
                        ]
                    }
                    "streams": [                    
                        {

                            "id": "",
                            "date": "",
                        
                            "listener": {

                                "id": "",
                                "nickname": "",
                            
                                "image": {
                                    "type": "",
                                    "filename": "",
                                },
                            }                    
                        }
                    ]
                }
        

    ERROR
    {
        "error": {
            "status": 400,
            "message": "string"
        }
    }



    "image": {
        "type": "",
        "filename": "",
    },

    "artist": {
        "id": "",
        "name": "",
        "bio": "",  

        "image": {
            "type": "",
            "filename": "",
        },
        "followers": {
            "total": "",
            "get-url": "https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}"
        }
    }
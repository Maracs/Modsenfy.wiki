    Albums: 
        Get Album:
        (done)	GET /albums/{id}
                Role: Unathorized User +
                Body:{}
                Response: 
                {
                    album_info: {
                        album_id: '',
                        album_name: '',
                        album_release: '',
                        album_type: '', 
                        album_streams: ''
                    },
                    artist: {
                        artist_info: {
                            artist_id: '',
                            artist_name: '',
                            artist_bio: '',  
                        },
                        image: {
                            image_type: '',
                            image_filename: '',
                        },
                        followers: {
                            total: '',
                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                        }
                    }
                    image: {
                        image_type: '',
                        image_filename: ''
                    },
                    tracks: [
                        {
                            track_info: {
                                track_id: '',
                                track_name: '',
                                track_streams: '',
                                track_genre: '',
                                track_duration: '',
                                track_genius: '',                  
                            },
                            audio: {
                                audio_filename: ''
                            },
                            artists: [
                                {
                                    artist_info:{
                                        artist_id: '',
                                        artist_name: '',
                                        artist_bio: '',  
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    },
                                    followers: {
                                        total: '',
                                        get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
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
                    album_name: '',
                    tracks: [
                        track_info: {
                            track_id: '',
                            track_name: '',
                            track_genre: '',
                            track_duration: '',
                            track_genius: '',
                        },
                        audio: {   //TODO
                            audio_filename: ''
                        },
                        artists: [
                            artist_id: ''
                        ]
                    ]                
                }               
                Response: {
                    id: ''
                }
        Update Album:
        (!done)	PUT /albums/{id}
                Role: artist owner +
                Body: {
                    album_name: '',
                    tracks: [
                        track_info: {
                            track_id: '',
                            track_name: '',
                            track_genre: '',
                            track_duration: '',
                            track_genius: '',
                        },
                        audio: {   //TODO
                            audio_filename: ''
                        },
                        artists: [
                            id: ''
                        ]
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
            Response: {
                    [
                        {
                            album_info: {
                                album_id: '',
                                album_name: '',
                                album_release: '',
                                album_type: '',
                                album_streams: '' 
                            },
                            artist: {
                                artist_info: {
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            }
                            image: {
                                image_type: '',
                                image_filename: ''
                            },
                            tracks: [
                                {
                                    track_info: {
                                        track_id: '',
                                        track_name: '',
                                        track_streams: '',
                                        track_genre: '',
                                        track_duration: '',
                                        track_genius: '',                  
                                    },
                                    audio: {
                                        audio_filename: ''
                                    },
                                    artists: [
                                        {
                                            artist_info:{
                                                artist_id: '',
                                                artist_name: '',
                                                artist_bio: '',  
                                            },
                                            image: {
                                                image_type: '',
                                                image_filename: '',
                                            },
                                            followers: {
                                                total: '',
                                                get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                            }
                                        },
                                    ]
                                }
                            ]
                        }
                    ]
                }
        Get Album Tracks:
        (done)	GET /albums/{id}/tracks?limit={20}&offset={0}
                Role: Unathorized User +
                Body: {}
                Response: {
                    album_info: {
                        album_id: '',
                        album_name: '',
                        album_release: '',
                        album_type: '', 
                        album_streams: ''
                    },
                    artist: {
                        artist_info: {
                            artist_id: '',
                            artist_name: '',
                            artist_bio: '',  
                        },
                        image: {
                            image_type: '',
                            image_filename: '',
                        },
                        followers: {
                            total: '',
                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                        }
                    }
                    image: {
                        image_type: '',
                        image_filename: ''
                    },
                    tracks: [
                        {
                            track_info: {
                                track_id: '',
                                track_name: '',
                                track_streams: '',
                                track_genre: '',
                                track_duration: '',
                                track_genius: '',                  
                            },
                            audio: {
                                audio_filename: ''
                            },
                            artists: [
                                {
                                    artist_info:{
                                        artist_id: '',
                                        artist_name: '',
                                        artist_bio: '',  
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    },
                                    followers: {
                                        total: '',
                                        get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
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
                Response: {
                    [
                        {
                            album_info: {
                                album_id: '',
                                album_name: '',
                                album_release: '',
                                album_type: '', 
                                album_streams: ''
                            },
                            artist: {
                                artist_info: {
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            }
                            image: {
                                image_type: '',
                                image_filename: ''
                            },
                            tracks: [
                                {
                                    track_info: {
                                        track_id: '',
                                        track_name: '',
                                        track_streams: '',
                                        track_genre: '',
                                        track_duration: '',
                                        track_genius: '',                  
                                    },
                                    audio: {
                                        audio_filename: ''
                                    },
                                    artists: [
                                        {
                                            artist_info:{
                                                artist_id: '',
                                                artist_name: '',
                                                artist_bio: '',  
                                            },
                                            image: {
                                                image_type: '',
                                                image_filename: '',
                                            },
                                            followers: {
                                                total: '',
                                                get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                            }
                                        },
                                    ]
                                }
                            ]
                        }
                    ]
                }
                

        Get Album Streams:
        (done)    GET /albums/{id}/streams?limit={20}&offset={0}
                Role: Artist owner +
                Body: {}
                Response: {
                    artist: {
                        artist_info:{
                            artist_id: '',
                            artist_name: '',
                            artist_bio: '',  
                        },
                        image: {
                            image_type: '',
                            image_filename: '',
                        },
                        followers: {
                            total: '',
                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                        }
                    }
                    streams: [
                        {
                            stream_info: {
                                stream_id: '',
                                stream_date: '',
                            },
                            listener: {
                                user_info:{
                                    user_id: '',
                                    user_nickname: '',
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                            }         
                            track: {
                                track_info: {
                                    track_id: '',
                                    track_name: '',
                                    track_streams: '',
                                    track_genre: '',
                                    track_duration: '',
                                    track_genius: '',                  
                                },
                                audio: {
                                    audio_filename: ''
                                },
                                artists: [
                                    {
                                        artist_info:{
                                            artist_id: '',
                                            artist_name: '',
                                            artist_bio: '',  
                                        },
                                        image: {
                                            image_type: '',
                                            image_filename: '',
                                        },
                                        followers: {
                                            total: '',
                                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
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
                        user_info: { 
                            user_nickname: '',
                            user_email: '',
                            password_hash: '',
                            details: {
                                user_info_lastname: '',
                                user_info_firstname: '',
                                user_info_middlename: '',
                                user_info_phone: '',
                                user_info_address: '',
                                user_info_registration_date: ''
                            },
                        },
                        image: {
                            image_type: '',
                            image_filename: '',
                        }
                    } 
                    Response: {
                        id: ''
                    }

            Get User's profile:
            (done)	GET /users/{id}
                    Role: Admin only
                    Body:{}
                    Response:
                    {
                        user_info:{
                            user_id: '',
                            user_nickname: '',
                            user_email: '',
                            details: {
                                user_info_lastname: '',
                                user_info_firstname: '',
                                user_info_middlename: '',
                                user_info_phone: '',
                                user_info_address: '',
                                user_info_registration_date: ''
                            },
                            role: ''
                        },
                        image: {
                            image_type: '',
                            image_filename: '',
                        }
                    } 

                    Role: Unathorized User +
                    Body:{}
                    Response:
                    {
                        user_info:{
                            user_id: '',
                            user_nickname: '',
                        },
                        image: {
                            image_type: '',
                            image_filename: '',
                        },
                    }

            Update User:
            (done)	PUT /users/{id}
                    Role: User owner +
                    Body: 
                    {
                        user_info:{
                            user_id: '',
                            user_nickname: '',
                            user_email: '',
                            details: {
                                user_info_lastname: '',
                                user_info_firstname: '',
                                user_info_middlename: '',
                                user_info_phone: '',
                                user_info_address: '',
                                user_info_registration_date: ''
                            },
                        },
                        image: {
                            image_type: '',
                            image_filename: '',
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
                        playlist_info:{
                            artist_id: '',
                            playlist_name: '',
                            playlist_release: '',
                        },
                        owner: {
                            user_info:{
                                user_id: '',
                                user_nickname: '',
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            },
                        },
                        followers: {
                            get-url: '',
                            total: 0
                        },
                        tracks: [
                            {
                                track_info: {
                                    track_id: '',
                                    track_name: '',
                                    track_streams: '',
                                    track_genre: '',
                                    track_duration: '',
                                    track_genius: '',                  
                                },
                                audio: {
                                    audio_filename: ''
                                },
                                artists: [
                                    {
                                        artist_info:{
                                            artist_id: '',
                                            artist_name: '',
                                            artist_bio: '',  
                                        },
                                        image: {
                                            image_type: '',
                                            image_filename: '',
                                        },
                                        followers: {
                                            total: '',
                                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                        }
                                    },
                                ]
                            }
                        ],
                        image: {
                            image_type: '',
                            image_filename: '',
                        },
                    }
            Create User's Playlist:
            (done)	POST /users/{id}/playlists
                    Role: User owner +
                    Body: {
                        playlist_name: '',
                        image: {
                            image_type: '',
                            image_filename: '',
                        },
                    }
                    Response: {
                        id: ''
                    }

            
            Get Several Request:
            (done)    GET /users/requests?limit={20}&offset={0}&status={accepted|declined|processing}
                    Role: User owner & admin
                    Body: {}
                    Response: {
                        [
                            {
                                request_info:{
                                    request_id: '',
                                    request_artist_name: '',
                                    request_artist_bio: '',
                                    request_time: '', 
                                    request_status: '',                                              
                                },
                                artist_image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                user: {
                                    user_info:{
                                        user_id: '',
                                        user_nickname: '',
                                        user_email: '',
                                        details: {
                                            user_info_lastname: '',
                                            user_info_firstname: '',
                                            user_info_middlename: '',
                                            user_info_phone: '',
                                            user_info_address: '',
                                            user_info_registration_date: ''
                                        },
                            
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    }
                                }
                            }
                        ]
                    }
            Get Request:
            (done)    GET /users/requests/{id}
                    Role: User owner & Admin
                    Body: {}
                    Response: {
                        request_info:{
                            request_id: '',
                            request_artist_name: '',
                            request_artist_bio: '',
                            request_time: '', 
                            request_status: '',                                              
                        },
                        artist_image: {
                            image_type: '',
                            image_filename: '',
                        },
                        user: {
                            user_info:{
                                user_id: '',
                                user_nickname: '',
                                user_email: '',
                                details: {
                                    user_info_lastname: '',
                                    user_info_firstname: '',
                                    user_info_middlename: '',
                                    user_info_phone: '',
                                    user_info_address: '',
                                    user_info_registration_date: ''
                                },
                    
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            }
                        }
                    }

            Answer Request:
            (done)    POST /users/requests/{id}/managing
                    Role: Admin
                    Body: {
                        answer: '{accept/decline}'
                    }
                    Response: {}

        Current User:
            Get User's profile:
            (done)	GET /me
                    Role: User
                    Body:{}
                    Response:
                    {
                        user_info:{
                            user_id: '',
                            user_nickname: '',
                            user_email: '',
                            details: {
                                user_info_lastname: '',
                                user_info_firstname: '',
                                user_info_middlename: '',
                                user_info_phone: '',
                                user_info_address: '',
                                user_info_registration_date: ''
                            },
                            role: ''
                        },
                        image: {
                            image_type: '',
                            image_filename: '',
                        }
                    } 

            Get User's top artists:
            (done)	GET /me/top/artists
                    Role: User owner
                    Body: {}
                    Response: { 
                        [
                            {
                                artist_info:{
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                    },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            }
                        ]
                }

            Get User's top tracks:
            (done)	GET /me/top/tracks
                    Role: User owner +
                    Body: {}
                    Response: {
                        [
                            {
                                track_info: {
                                    track_id: '',
                                    track_name: '',
                                    track_streams: '',
                                    track_genre: '',
                                    track_duration: '',
                                    track_genius: '',
                                },
                                audio: {
                                    audio_filename: ''
                                },
                                artists: [
                                    {
                                        artist_info:{
                                            artist_id: '',
                                            artist_name: '',
                                            artist_bio: '',  
                                        },
                                        image: {
                                            image_type: '',
                                            image_filename: '',
                                        },
                                        followers: {
                                            total: '',
                                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                        }
                                    },
                                ]
                                album: {
                                    album_info: {
                                        album_id: '',
                                        album_name: '',
                                        album_release: '',
                                        album_type: '', 
                                        album_streams: ''
                                    },
                                    artist: {
                                        artist_info: {
                                            artist_id: '',
                                            artist_name: '',
                                            artist_bio: '',  
                                        },
                                        image: {
                                            image_type: '',
                                            image_filename: '',
                                        },
                                        followers: {
                                            total: '',
                                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                        }
                                    }
                                    image: {
                                        image_type: '',
                                        image_filename: ''
                                    },
                                }

                            }
                        ]
                    }

            Get User's saved Albums:
            (done)	GET /me/albums?limit={20}&offset={0}
                    Role: User owner +
                    Body: {}
                    Response: {
                        [
                            {
                                album_info: {
                                    album_id: '',
                                    album_name: '',
                                    album_release: '',
                                    album_type: '',
                                    album_streams: '' 
                                },
                                artist: {
                                    artist_info: {
                                        artist_id: '',
                                        artist_name: '',
                                        artist_bio: '',  
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    },
                                    followers: {
                                        total: '',
                                        get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                    }
                                }
                                image: {
                                    image_type: '',
                                    image_filename: ''
                                },
                                tracks: [
                                    {
                                        track_info: {
                                            track_id: '',
                                            track_name: '',
                                            track_streams: '',
                                            track_genre: '',
                                            track_duration: '',
                                            track_genius: '',                  
                                        },
                                        audio: {
                                            audio_filename: ''
                                        },
                                        artists: [
                                            {
                                                artist_info:{
                                                    artist_id: '',
                                                    artist_name: '',
                                                    artist_bio: '',  
                                                },
                                                image: {
                                                    image_type: '',
                                                    image_filename: '',
                                                },
                                                followers: {
                                                    total: '',
                                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                                }
                                            },
                                        ]
                                    }
                                ]
                            }
                        ]
                    }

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
                    Response: {
                        [
                            {
                                playlist_info:{
                                    playlist_id: '',
                                    playlist_name: '',
                                    playlist_release: '',
                                },
                                owner: {
                                    user_info: {
                                        user_id: '',
                                        user_nickname: '',
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    },
                                },
                                followers: {
                                    get-url: '',
                                    total: 0
                                },
                                tracks: [
                                    {
                                        track_info: {
                                            track_id: '',
                                            track_name: '',
                                            track_streams: '',
                                            track_genre: '',
                                            track_duration: '',
                                            track_genius: '',                  
                                        },
                                        audio: {
                                            audio_filename: ''
                                        },
                                        artists: [
                                            {
                                                artist_info:{
                                                    artist_id: '',
                                                    artist_name: '',
                                                    artist_bio: '',  
                                                },
                                                image: {
                                                    image_type: '',
                                                    image_filename: '',
                                                },
                                                followers: {
                                                    total: '',
                                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                                }
                                            },
                                        ]
                                    }
                                ],
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                            }
                        ]
                    }

            Get User's Tracks:
            (done)	GET /me/tracks?limit={20}&offset={0}
                    Role: User owner +
                    Body: {}
                    Response: {
                        [
                            {
                                track_info: {
                                    track_id: '',
                                    track_name: '',
                                    track_streams: '',
                                    track_genre: '',
                                    track_duration: '',
                                    track_genius: '',
                                },
                                audio: {
                                    audio_filename: ''
                                },
                                artists: [
                                    {
                                        artist_info:{
                                            artist_id: '',
                                            artist_name: '',
                                            artist_bio: '',  
                                        },
                                        image: {
                                            image_type: '',
                                            image_filename: '',
                                        },
                                        followers: {
                                            total: '',
                                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                        }
                                    },
                                ]
                                album: {
                                    album_info: {
                                        album_id: '',
                                        album_name: '',
                                        album_release: '',
                                        album_type: '', 
                                        album_streams: ''
                                    },
                                    artist: {
                                        artist_info: {
                                            artist_id: '',
                                            artist_name: '',
                                            artist_bio: '',  
                                        },
                                        image: {
                                            image_type: '',
                                            image_filename: '',
                                        },
                                        followers: {
                                            total: '',
                                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                        }
                                    }
                                    image: {
                                        image_type: '',
                                        image_filename: ''
                                    },
                                }
                            }
                        ]
                    }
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
                    Response: {
                        [
                            {
                                artist_info:{
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            }
                        ]
                    }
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
                    Body: {
                        request_info:{
                            request_id: '',
                            request_artist_name: '',
                            request_artist_bio: '',                                           
                        },
                        artist_image: {
                            image_type: '',
                            image_filename: '',
                        },
                        user: {
                            user_info:{
                                user_id: '',
                                user_nickname: '',
                                user_email: '',
                                details: {
                                    user_info_lastname: '',
                                    user_info_firstname: '',
                                    user_info_middlename: '',
                                    user_info_phone: '',
                                    user_info_address: '',
                                    user_info_registration_date: ''
                                },
                    
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            }
                        }
                    }
                    Response: {}
            Get Request:
            (done)  GET /me/become-artist/{id}
                    Role: User owner +
                    Body: {}
                    Response: {
                        request_info:{
                            request_id: '',
                            request_artist_name: '',
                            request_artist_bio: '',   
                            request_status: '',                                        
                        },
                        artist_image: {
                            image_type: '',
                            image_filename: '',
                        },
                        user: {
                            user_info:{
                                user_id: '',
                                user_nickname: '',
                                user_email: '',
                                details: {
                                    user_info_lastname: '',
                                    user_info_firstname: '',
                                    user_info_middlename: '',
                                    user_info_phone: '',
                                    user_info_address: '',
                                    user_info_registration_date: ''
                                },
                    
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            }
                        }
                    }
            Get Several Request:
            (done)    GET /me/become-artist?limit={20}&offset={0}&status={accepted|declined|processing}
                Role: User owner +
                    Body: {}
                    Response: {
                        [
                            {
                                request_info:{
                                    request_id: '',
                                    request_artist_name: '',
                                    request_artist_bio: '',  
                                    request_status: '',                                            
                                },
                                artist_image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                user: {
                                    user_info:{
                                        user_id: '',
                                        user_nickname: '',
                                        user_email: '',
                                        details: {
                                            user_info_lastname: '',
                                            user_info_firstname: '',
                                            user_info_middlename: '',
                                            user_info_phone: '',
                                            user_info_address: '',
                                            user_info_registration_date: ''
                                        },
                            
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    }
                                }
                            }
                        ]
                    }

            Get User Stream History:
            (done)   GET /me/streams?limit={20}&offset={0}
                    Role: User owner +
                    Body: {}
                    Response: {
                        listener: {
                            user_info:{
                                user_id: '',
                                user_nickname: '',
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            },
                        },
                        streams: [
                            {
                                stream_info: {
                                    stream_id: '',
                                    stream_date: '',
                                },
                                
                                        
                                track: {
                                    track_info: {
                                        track_id: '',
                                        track_name: '',
                                        track_streams: '',
                                        track_genre: '',
                                        track_duration: '',
                                        track_genius: '',                  
                                    },
                                    audio: {
                                        audio_filename: ''
                                    },
                                    artists: [
                                        {
                                            artist_info:{
                                                artist_id: '',
                                                artist_name: '',
                                                artist_bio: '',  
                                            },
                                            image: {
                                                image_type: '',
                                                image_filename: '',
                                            },
                                            followers: {
                                                total: '',
                                                get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                            }
                                        },
                                    ]
                                }
                            }
                        ]
                    }




    Artists:
        Get Artist:
        (done)	GET /artists/{id}
                Role: Unathorized User+
                Body:{}
                Response:
                {
                    artist_info:{
                        artist_id: '',
                        artist_name: '',
                        artist_bio: '',  
                    },
                    image: {
                        image_type: '',
                        image_filename: '',
                    },
                    followers: {
                        total: '',
                        get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                    }
                }

        Create Artist:
        (done)	POST /artists
                Role: Admin 
                Body: 
                {
                    artist_info:{    
                        artist_id: '',               
                        artist_name: '',
                        artist_bio: '',  
                    },
                    image: {
                        image_type: '',
                        image_filename: '',
                    },                
                }
                Response: {
                    id: ''
                }

        Update Artist:
        (done)	PUT /artists/{id}
                Role: Artist owner + 
                Body: 
                {
                    artist_info:{   
                        artist_id: '',                
                        artist_name: '',
                        artist_bio: '',  
                    },
                    image: {
                        image_type: '',
                        image_filename: '',
                    },                
                }
                Response: {}
        Delete Artist:
        (done)	DELETE /artists/{id}
                Role: Artist owner + 
                Body: {}
                Response: {}
        Get several Artists:
        (done)	GET /artists?ids={1,2,...,k}
                Role: Unathorized User+
                Body:{}
                Response:{
                    [
                        {
                            artist_info:{
                                artist_id: '',
                                artist_name: '',
                                artist_bio: '',  
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            },
                            followers: {
                                total: '',
                                get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                            }
                        }
                    ]
                }
        Get Artist's Albums: (по жанрам, например)
        (done)	GET /artists/{id}/albums?limit={20}&offset={0}&type=[album,single]
                Role: Unathorized User +
                Body: {}
                Response: {
                    [
                        {
                            album_info: {
                                album_id: '',
                                album_name: '',
                                album_release: '',
                                album_type: '',
                                album_streams: '' 
                            },
                            artist: {
                                artist_info: {
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            }
                            image: {
                                image_type: '',
                                image_filename: ''
                            },
                            tracks: [
                                {
                                    track_info: {
                                        track_id: '',
                                        track_name: '',
                                        track_streams: '',
                                        track_genre: '',
                                        track_duration: '',
                                        track_genius: '',                  
                                    },
                                    audio: {
                                        audio_filename: ''
                                    },
                                    artists: [
                                        {
                                            artist_info:{
                                                artist_id: '',
                                                artist_name: '',
                                                artist_bio: '',  
                                            },
                                            image: {
                                                image_type: '',
                                                image_filename: '',
                                            },
                                            followers: {
                                                total: '',
                                                get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                            }
                                        },
                                    ]
                                }
                            ]
                        }
                    ]
                }

        Get Artist's top Tracks:
        (done)	GET /artists/{id}/top-tracks?limit={20}&offset={0}
                Role: Unathorized User +
                Body: {}
                Response: {
                    [
                        {
                            track_info: {
                                track_id: '',
                                track_name: '',
                                track_streams: '',
                                track_genre: '',
                                track_duration: '',
                                track_genius: '',
                            },
                            audio: {
                                audio_filename: ''
                            },
                            artists: [
                                {
                                    artist_info:{
                                        artist_id: '',
                                        artist_name: '',
                                        artist_bio: '',  
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    },
                                    followers: {
                                        total: '',
                                        get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                    }
                                },
                            ]
                            album: {
                                album_info: {
                                    album_id: '',
                                    album_name: '',
                                    album_release: '',
                                    album_type: '', 
                                    album_streams: ''
                                },
                                artist: {
                                    artist_info: {
                                        artist_id: '',
                                        artist_name: '',
                                        artist_bio: '',  
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    },
                                    followers: {
                                        total: '',
                                        get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                    }
                                }
                                image: {
                                    image_type: '',
                                    image_filename: ''
                                },
                            }

                        }
                    ]
                }


        Get Artist Streams:
        (done)    GET /artists/{id}/streams?limit={20}&offset={0}
                Role: Artist owner +
                Body: {}
                Response: {    
                    [
                        {
                            stream_info: {
                                stream_id: '',
                                stream_date: '',
                            },
                            listener: {
                                user_info: {
                                    user_id: '',
                                    user_nickname: '',
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                            }
                                        
                            track: {
                                track_info: {
                                    track_id: '',
                                    track_name: '',
                                    track_streams: '',
                                    track_genre: '',
                                    track_duration: '',
                                    track_genius: '',                  
                                },
                                audio: {
                                    audio_filename: ''
                                },
                                artists: [
                                    {
                                        artist_info:{
                                            artist_id: '',
                                            artist_name: '',
                                            artist_bio: '',  
                                        },
                                        image: {
                                            image_type: '',
                                            image_filename: '',
                                        },
                                        followers: {
                                            total: '',
                                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                        }
                                    },
                                ]
                            }
                        }
                    ]
                }

        Get Artist Followers:
        (done)    GET /artists/{id}/followers?limit={20}&offset={0}
                Role: Artist owner +
                Body: {}
                Response: {
                    [
                        {
                            user_info:{
                                user_id: '',
                                user_nickname: '',
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            }
                        } 
                    ]
                }

    Genres:
        Get Genres:
        (done)	GET /genres
            Role: Unathorized User +
            Body: {}
            Response: {
                [
                    genre_name: '',
                ]
            }


    Playlists:
        Get Playlist:
        (done)	GET /playlists/{id}
                Role: Unathorized User +
                Body:{}
                Response:
                {
                    playlist_info:{
                        playlist_id: '',
                        playlist_name: '',
                        playlist_release: '',
                    },
                    owner: {
                        user_info:{
                            user_id: '',
                            user_nickname: '',
                        },
                        image: {
                            image_type: '',
                            image_filename: '',
                        },
                    },
                    followers: {
                        get-url: '',
                        total: 0
                    },
                    tracks: [
                        {
                            track_info: {
                                track_id: '',
                                track_name: '',
                                track_streams: '',
                                track_genre: '',
                                track_duration: '',
                                track_genius: '',                  
                            },
                            audio: {
                                audio_filename: ''
                            },
                            artists: [
                                {
                                    artist_info:{
                                        artist_id: '',
                                        artist_name: '',
                                        artist_bio: '',  
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    },
                                    followers: {
                                        total: '',
                                        get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                    }
                                },
                            ]
                        }
                    ],
                    image: {
                        image_type: '',
                        image_filename: '',
                    },
                }

        Update Playlist:
        (done)	PUT /playlists/{id}
                Role: User owner +
                Body: {
                    playlist_info:{
                        playlist_name: '',
                    },
                    
                    tracks: [
                        track_id: ''
                    ],
                    image: {
                        image_type: '',
                        image_filename: '',
                    },
                }
                Response: {}


        Get Playlist Tracks:
        (done)	GET /playlists/{id}/tracks
                Role: Unathorized User+
                Body:{}
                Response: 
                {
                    [
                        track_info: {
                            track_id: ''
                            track_name: '',
                            track_streams: '',
                            track_genre: '',
                            track_duration: '',
                            track_genius: '',
                        },
                        audio: {
                            audio_filename: ''
                        },
                        artists: [
                            {
                                artist_info:{
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            },
                        ]
                        album: {
                            album_info: {
                                album_id: '',
                                album_name: '',
                                album_release: '',
                                album_type: '', 
                                album_streams: ''
                            },
                            artist: {
                                artist_info: {
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            }
                            image: {
                                image_type: '',
                                image_filename: ''
                            },
                        }
                    ]
                }  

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
        Get Playlist Cover image:
        (done)	GET /playlists/{id}/images
                Role: Unathorized User +
                Body: {}
                Response: {
                    [
                        image: {
                            image_type: '',
                            image_filename: '',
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
        (done)    GET /playlists/{id}/streams?limit={20}&offset={0}
                Role: User owner
                Body: {}
                Response: {
                    [
                        stream_info: {
                            stream_id: '',
                            stream_date: '',
                        },
                        listener: {
                                user_info:{
                                user_id: '',
                                user_nickname: '',
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            },
                        }         
                        track: {
                            track_info: {
                                track_id: '',
                                track_name: '',
                                track_streams: '',
                                track_genre: '',
                                track_duration: '',
                                track_genius: '',                  
                            },
                            audio: {
                                audio_filename: ''
                            },
                            artists: [
                                {
                                    artist_info:{
                                        artist_id: '',
                                        artist_name: '',
                                        artist_bio: '',  
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    },
                                    followers: {
                                        total: '',
                                        get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                    }
                                },
                            ],
                            album: {
                                album_info: {
                                    album_id: '',
                                    album_name: '',
                                    album_release: '',
                                    album_type: '', 
                                    album_streams: ''
                                },
                                artist: {
                                    artist_info: {
                                        artist_id: '',
                                        artist_name: '',
                                        artist_bio: '',  
                                    },
                                    image: {
                                        image_type: '',
                                        image_filename: '',
                                    },
                                    followers: {
                                        total: '',
                                        get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                    }
                                }
                                image: {
                                    image_type: '',
                                    image_filename: ''
                                },
                            }
                        }
                    ]
                }


    Search:
        Search for Item:
        (done)    GET /search?q={name:Abc%date:"mm-dd-yyyy"%genre:rap}
    &type=["album","artist","playlist","track"]&limit={20}&offset={0}
            Role: Unathorized User +
            Body: {}
            Response: {
                albums: [
                    {
                        album_info: {
                            album_id: '',
                            album_name: '',
                            album_release: '',
                            album_type: '', 
                            album_streams: ''
                        },
                        artist: {
                            artist_info: {
                                artist_id: '',
                                artist_name: '',
                                artist_bio: '',  
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            },
                            followers: {
                                total: '',
                                get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                            }
                        }
                        image: {
                            image_type: '',
                            image_filename: ''
                        },
                        tracks: [
                            {
                                track_info: {
                                    track_id: '',
                                    track_name: '',
                                    track_streams: '',
                                    track_genre: '',
                                    track_duration: '',
                                    track_genius: '',                  
                                },
                                audio: {
                                    audio_filename: ''
                                },
                                artists: [
                                    {
                                        artist_info:{
                                            artist_id: '',
                                            artist_name: '',
                                            artist_bio: '',  
                                        },
                                        image: {
                                            image_type: '',
                                            image_filename: '',
                                        },
                                        followers: {
                                            total: '',
                                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                        }
                                    },
                                ]
                            }
                        ] 
                    }
                ],
                artists: [
                    {
                        artist_info:{
                            artist_id: '',
                            artist_name: '',
                            artist_bio: '',  
                        },
                        image: {
                            image_type: '',
                            image_filename: '',
                        },
                        followers: {
                            total: '',
                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                        }
                    }
                ],
                playlists: [
                    {
                        playlist_info:{
                            playlist_id: '',
                            playlist_name: '',
                            playlist_release: '',
                        },
                        owner: {
                            user_info:{
                                user_id: '',
                                user_nickname: '',
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            },
                        },
                        followers: {
                            get-url: '',
                            total: 0
                        },
                        tracks: [
                            {
                                track_info: {
                                    track_id: '',
                                    track_name: '',
                                    track_streams: '',
                                    track_genre: '',
                                    track_duration: '',
                                    track_genius: '',                  
                                },
                                audio: {
                                    audio_filename: ''
                                },
                                artists: [
                                    {
                                        artist_info:{
                                            artist_id: '',
                                            artist_name: '',
                                            artist_bio: '',  
                                        },
                                        image: {
                                            image_type: '',
                                            image_filename: '',
                                        },
                                        followers: {
                                            total: '',
                                            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                        }
                                    },
                                ]
                            }
                        ],
                        image: {
                            image_type: '',
                            image_filename: '',
                        },
                    }
                ],
                tracks: [
                    {
                        track_info: {
                            track_id: '',
                            track_name: '',
                            track_streams: '',
                            track_genre: '',
                            track_duration: '',
                            track_genius: '',
                        },
                        audio: {
                            audio_filename: ''
                        },
                        artists: [
                            {
                                artist_info:{
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            },
                        ]
                        album: {
                            album_info: {
                                album_id: '',
                                album_name: '',
                                album_release: '',
                                album_type: '', 
                                album_streams: ''
                            },
                            artist: {
                                artist_info: {
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            }
                            image: {
                                image_type: '',
                                image_filename: ''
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
                    track_info: {
                        track_id: '',
                        track_name: '',
                        track_genre: '',
                        track_duration: '',
                        track_genius: '',
                    },
                    audio: {
                        audio_filename: ''
                    },
                    artists: [
                        artist_id: '',
                    ],
                    album_id: ''
                }
                Response: {
                    id: ''
                }
        Get Track:
        (done)	GET /tracks/{id}
                Role: Unathorized User+
                Body:{}
                Response: 
                {
                    track_info: {
                        track_id: '',
                        track_name: '',
                        track_streams: '',
                        track_genre: '',
                        track_duration: '',
                        track_genius: '',
                    },
                    audio: {
                        audio_filename: ''
                    },
                    artists: [
                        {
                            artist_info:{
                                artist_id: '',
                                artist_name: '',
                                artist_bio: '',  
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            },
                            followers: {
                                total: '',
                                get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                            }
                        },
                    ]
                    album: {
                        album_info: {
                            album_id: '',
                            album_name: '',
                            album_release: '',
                            album_type: '', 
                            album_streams: ''
                        },
                        artist: {
                            artist_info: {
                                artist_id: '',
                                artist_name: '',
                                artist_bio: '',  
                            },
                            image: {
                                image_type: '',
                                image_filename: '',
                            },
                            followers: {
                                total: '',
                                get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                            }
                        }
                        image: {
                            image_type: '',
                            image_filename: ''
                        },
                    }

                }
        Update Track:
        (done)	PUT /tracks/{id}
                Role: Artist owner
                Body: {
                    track_info: {
                        track_id: ''
                        track_name: '',
                        track_genre: '',
                        track_duration: '',
                        track_genius: '',
                    },
                    audio: {
                        audio_filename: ''
                    },
                    artists: [
                        artist_id: '',
                    ],
                    album_id: ''
                }
                Response: {
                    id: ''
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
                {
                    [
                        track_info: {
                            track_id: ''
                            track_name: '',
                            track_streams: '',
                            track_genre: '',
                            track_duration: '',
                            track_genius: '',
                        },
                        audio: {
                            audio_filename: ''
                        },
                        artists: [
                            {
                                artist_info:{
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            },
                        ],
                        album: {
                            album_info: {
                                album_id: '',
                                album_name: '',
                                album_release: '',
                                album_type: '', 
                                album_streams: ''
                            },
                            artist: {
                                artist_info: {
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            }
                            image: {
                                image_type: '',
                                image_filename: ''
                            },
                        }
                    ]
                }  
        
        Get Track Streams:
        (done)    GET /tracks/{id}/streams?limit={20}&offset={0}
                Role: Artist owner +
                Body: {}
                Response: {
                    track: {
                        track_info: {
                            track_id: '',
                            track_name: '',
                            track_streams: '',
                            track_genre: '',
                            track_duration: '',
                            track_genius: '',                  
                        },
                        audio: {
                            audio_filename: ''
                        },
                        artists: [
                            {
                                artist_info:{
                                    artist_id: '',
                                    artist_name: '',
                                    artist_bio: '',  
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
                                },
                                followers: {
                                    total: '',
                                    get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
                                }
                            },
                        ]
                    }
                    streams: [                    
                        {
                            stream_info: {
                                stream_id: '',
                                stream_date: '',
                            },
                            listener: {
                                    user_info:{
                                    user_id: '',
                                    user_nickname: '',
                                },
                                image: {
                                    image_type: '',
                                    image_filename: '',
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



    image: {
        image_type: '',
        image_filename: '',
    },

    artist: {
        artist_info:{
            artist_id: '',
            artist_name: '',
            artist_bio: '',  
        },
        image: {
            image_type: '',
            image_filename: '',
        },
        followers: {
            total: '',
            get-url: 'https://modsenfy.by/artists/{id}/followers?limit={20}&offset={0}'
        }
    }
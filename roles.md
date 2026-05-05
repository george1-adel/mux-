## https://dashboard.mux.com/login / https://dashboard.mux.com/signup

    - we can sign in by google and githup >> "georgeadelpro@gmail.com / WaF@dY!F@1GG" ؟ WaF@dY!F@1GGG

    - https://dashboard.mux.com/signup?invite_id=45ce20bf-11ba-4d4b-8b0c-ab7a50901710&type=video

## login :

api.mux.com Post /ui/v1/session

## creat organizations

    - **note** : ** It consists of organizations,
                    and within each organization you
                    can create a different environment**

1. to organizations : https://dashboard.mux.com/organization/new
2. to environment : https://dashboard.mux.com/organizations/18lj8l/environment/new

in environment : Type and Member Access

# type :

    - develpment
    - production
    - staging
    - QA

# Member Access :

    - all members
    - Admins only

## {note for attake suffer}

- can you make 2 environment only into one organizations if you need make more you must be Upgrade

## profile -> https://dashboard.mux.com/account/profile

    updata:
     - api.mux.com /ui/v1/users/lr6cbg
    logout:
     - api.mux.com  DELETE /ui/v1/session
    change password :
     - api.mux.com   PUT /ui/v1/users/lr6cbg

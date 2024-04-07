```mermaid
classDiagram
    class User{
        <<abstract>>
        +login(username: String, password: String) : int
    }

    class RegisteredUser{
        -username: String
        -password: String
        -profile: Profile
        -blockedUsers: List~RegisteredUser~
        -likedPosts: List~Post~
        +createPost(post: Post)
        +createComment(comment: Comment)
        +likePost(post: Post)
        +unlikePost(post: Post)
        +getUsername() : String
        +getPasword() : String
        +getProfile() : Profile
        +getBlockedUsers() : List~RegisteredUser~
        +setUsername(username: String)
        +setPassword(password: String)
        +blockUser(username: String)
        +unblockUser(username: String)
        +followUser(user: RegisteredUser)
        +unfollowUser(user: RegisteredUser)
        +updateProfile(parameters: Map~key: String, value: Object~)
        +logout() : int
    }

    class GuestUser{
        +register(username: String, password: String) : int
    }

    class Content{
        -author: RegisteredUser
        -creationTimestamp: int
        -editTimestamp: int
        -text: String
        -likeList: List~RegisteredUser~
        +getAuthor() : RegisteredUser
        +getCreationTimestamp() : int
        +getEditTimestamp() : int
        +editContent(text: String)
        +getLikeList() : List~RegisteredUser~
    }
    
    class Post{
        -postID: String
        -comments: List~Comment~
        -imageURL: String
        -videoURL: String
        -tag: String
        +getPostID()
        +getComments() : List~String~
        +getImage() : String
        +getVideo() : String
        +getTag() : String
    }

    class Comment{
        -commentID: String
        -parentPost: Post
        +getCommentID() : String
        +getParentPost() : String
    }

    class SearchEngine{
        -searchHistory: List~String~
        -filter: Filter
        +updateHistory(newSearch: String)
        +getUserResults() List~RegisteredUser~
        +getPostResults() List~Post~
    }

    class Feed{
        -postList: List~Post~
        +getPostList() : List~Post~
    }

    class Profile{
        -followingList: List~RegisteredUser~
        -followerList: List~RegisteredUser~
        -sharedPosts: List~Post~
        -bio: String
        -publicName: String
        -profilePicture: String
        -socialPlatforms: List~String~
        -private: boolean
        +getFollowingList(): List~RegisteredUser~
        +getFollowerList(): List~RegisteredUser~
        +getSharedPosts(): List~Post~
        +getBio(): String
        +getPublicName(): String
        +getProfilePicture(): String
        +getSocialPlatforms(): List~String~
        +getPrivate(): boolean
    }

    class Filter{
        -parameters: Map~fieldKey: String, fieldValue: Object~
        +getParameters() : Map~fieldKey: String, fieldValue: Object~
        +addParameter(key: String, value: Object)
        +removeParameter(key: String)
    }

    User <|-- RegisteredUser
    User <|-- GuestUser
    
    Post "1" -- "0..*" RegisteredUser : interaccts
    Profile "1" *-- "1" RegisteredUser : owns

    Post "1" --* "0..*" Comment : owns

    RegisteredUser "0..*" -- "0..*" RegisteredUser : interacts

    Content <|-- Post
    Content <|-- Comment

    Content "*" -- "1" RegisteredUser : owns

    User -- SearchEngine : uses
    RegisteredUser -- Feed : has
    SearchEngine -- Filter : uses

```
# Profile_Bean.java <br>
```
//User profile of Facebook app
public class Profile_Bean implements Serializable {
	//class variables
	private String user_name; //user's name
	private String email; //user's email
	private String profile_picture; //user's profile picture
	private String id; //user's ID
	private String access_token; //user's access token
	
	//methods
	//get user access token
	public String getAccess_token() {
		return access_token;
	}
	//set access token
	public void setAccess_token(String access_token) {
		this.access_token = access_token;
	}
	//get user's name
	public String getUser_name() {
		return user_name;
	}
	//set user's name
	public void setUser_name(String user_name) {
		this.user_name = user_name;
	}
	// get user's email
	public String getEmail() {
		return email;
	}
	//set user's email
	public void setEmail(String email) {
		this.email = email;
	}
	//get user Facebook profile picture
	public String getProfile_picture() {
		return profile_picture;
	}
	//set user Facebook profile picture
	public void setProfile_picture(String profile_picture) {
		this.profile_picture = profile_picture;
	}
	//get user ID
	public String getId() {
		return id;
	}
	//set user ID
	public void setId(String id) {
		this.id = id;
	}	
}
```
# Post_Use_Bean.java <br>
```
//User posts class
public class Post_Use_Bean {
	private String message; //post content
	private String story; //post to story
	private String created_time; //time of the post
	private String id; //post ID
	private String paging_previous; //previous page
	private String paging_next; //next page
	
	//methods
	//just basic get value and set value for each class variables
	public String getPaging_previous() {
		return paging_previous;
	}
	public void setPaging_previous(String paging_previous) {
		this.paging_previous = paging_previous;
	}
	public String getPaging_next() {
		return paging_next;
	}
	public void setPaging_next(String paging_next) {
		this.paging_next = paging_next;
	}
	public String getMessage() {
		return message;
	}
	public void setMessage(String message) {
		this.message = message;
	}
	public String getStory() {
		return story;
	}
	public void setStory(String story) {
		this.story = story;
	}
	public String getCreated_time() {
		return created_time;
	}
	public void setCreated_time(String created_time) {
		this.created_time = created_time;
	}
	public String getId() {
		return id;
	}
	public void setId(String id) {
		this.id = id;
	}
}
```
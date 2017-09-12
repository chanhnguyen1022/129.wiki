package fjs.cs.dao;

public interface UserDao {

	public boolean authenticate(String UserId, String Password);
}

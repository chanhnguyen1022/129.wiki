package fjs.cs.dao.Impl;

import org.hibernate.Query;
import org.hibernate.Session;

import org.springframework.orm.hibernate3.support.HibernateDaoSupport;

import fjs.cs.dao.UserDao;

public class UserDaoImpl extends HibernateDaoSupport implements UserDao {
	@Override
	public boolean authenticate(String UserId, String Password) {
		try {
		Session session= getSessionFactory().openSession();
		String sql="SELECT COUNT(*) AS CNT FROM MSTUSER WHERE USERID= :USERID AND PASSWORD= :PASSWORD AND DELETE_YMD IS NULL";
		Query query=session.createQuery(sql);
		query.setParameter("USERID", UserId);
		query.setParameter("PASSWORD", Password);
		
		
		int  cnt =query.executeUpdate();		
		if (cnt==1) {
			//Truong hop userid va password hop le return true.
				return true;
			}
		} catch (Exception e) {
			e.printStackTrace();
		}
		return false;
}
}

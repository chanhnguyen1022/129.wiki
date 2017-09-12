package fjs.cs.dao.Impl;

import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

import org.hibernate.Criteria;
import org.hibernate.Query;
import org.hibernate.SQLQuery;
import org.hibernate.Session;
import org.hibernate.SessionFactory;

import org.springframework.jdbc.object.SqlQuery;
import org.springframework.orm.hibernate3.support.HibernateDaoSupport;

import fjs.cs.action.form.CustomerForm;
import fjs.cs.action.form.EditForm;
import fjs.cs.action.form.SearchForm;
import fjs.cs.dao.CustomerDao;

public class CustomerDaoImpl extends HibernateDaoSupport implements CustomerDao{

	private final int LIMIT = 15;
	// Ket qua cua viec edit hay add customer.
	private boolean check = false;
	@Override
	
	public List<CustomerForm> getAllcustomers(int index, SearchForm searchForm) {
		List<CustomerForm> customers = new ArrayList<CustomerForm>();
		
			StringBuffer sql = new StringBuffer();
			int start = index * LIMIT;
			int end = start + LIMIT;
			sql.append("SELECT * FROM ( SELECT *, ROW_NUMBER() OVER (ORDER BY CUSTOMER_ID ) as row FROM MSTCUSTOMER WHERE DELETE_YMD IS NULL ");
			
			if (searchForm != null) {
				changeQuery(sql, searchForm);
			}
			sql.append(" ) a WHERE row > "+ start + " and row <= " + end);
			
		try {
			
			Session session= getSessionFactory().openSession();
			//Query query=session.createQuery(sql);
//			query.setResultTransformer(Criteria.ALIAS_TO_ENTITY_MAP);
//	        List data = query.list();


		
			
		}catch (Exception e) {
			// TODO: handle exception
		}


		return customers;

	}

	private void changeQuery(StringBuffer query, SearchForm searchForm) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public int countCustomers() throws SQLException {
		// TODO Auto-generated method stub
		return 0;
	}

	@Override
	public void deleted(int i) throws SQLException {
		// TODO Auto-generated method stub
		
	}

	@Override
	public boolean EditCustomer(EditForm ef) {
		// TODO Auto-generated method stub
		return false;
	}

	@Override
	public boolean addCustomer(EditForm ac) throws SQLException {
		// TODO Auto-generated method stub
		return false;
	}

	@Override
	public EditForm getEditForm(int userid) throws SQLException {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public int getPSNCDbyUsername(String customername) throws SQLException {
		// TODO Auto-generated method stub
		return 0;
	}

	@Override
	public List<CustomerForm> searchCustomers(SearchForm searchForm) {
		// TODO Auto-generated method stub
		return null;
	}

}

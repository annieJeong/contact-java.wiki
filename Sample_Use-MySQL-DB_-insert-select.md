package sample;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;


public class WorkTest {

	public static void main(String[] args) throws IOException {
		String choice = "";
		do {
			view();
			
			BufferedReader br = new BufferedReader(
					new InputStreamReader(System.in));
			
			choice = br.readLine();
			
			if (choice.startsWith("1")) {
				System.out.println(">> 1. 사용자 생성");
				insertUser();
			}
			else if (choice.startsWith("2")) {
				System.out.println(">> 2. 사용자 목록보기");
				allUserDisplay();
			}
			else if (choice.trim().toUpperCase().startsWith("Q")){
				System.out.println("종료하셨습니다...");
				break;
			}
			else {
				System.out.println("잘못누르셨습니다.");
			}
			
		} while (true);
	}
	
	public static void view(){
		System.out.println("====================");
		System.out.println("1. 사용자생성");
		System.out.println("2. 사용자 전체보기");
		System.out.println("Q. 종료");
		System.out.println("====================");
		System.out.print("Press >>");
	}
	
	public static void insertUser(){
		Connection conn = null;
		try{
			//1. establish connection
			conn = DriverManager.getConnection("jdbc:mysql://localhost/world","root","1234");
			//2. Prepare query for mysql
			String sql = "insert into contact_user(User_Name,User_Email,User_Age,User_Addr) values(?,?,?,?);";
			PreparedStatement pstmt = conn.prepareStatement(sql);	//sql injection 공격을 막을 수 있다.
			
			//값입력받아서 넘기기.
			String[] column= getColumn();
			
			pstmt.setString(1,column[0]);
			pstmt.setString(2,column[1]);
			pstmt.setInt(3,Integer.parseInt(column[2]));
			pstmt.setString(4,column[3]);
			
			pstmt.executeUpdate();
			
			System.out.println("Insert Ok");
		}catch(SQLException se){
			se.printStackTrace();
			System.out.println("Insert Fail");

		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}finally{
			try {
				if(conn != null) {conn.close(); }	
			} catch (SQLException e) {}
			System.out.println("Connection Close");
		}
	}
	
	public static void allUserDisplay(){
		Connection conn = null;
		try{
			//1. establish connection
			conn = DriverManager.getConnection("jdbc:mysql://localhost/world","root","1234");
			//2. Prepare query for mysql
			String sql = "SELECT * FROM contact_user ;";
			PreparedStatement pstmt = conn.prepareStatement(sql);
			ResultSet rs = pstmt.executeQuery();
			
			while(rs.next()){	

				String name 		= rs.getString("User_Name");	
				String email		= rs.getString("User_Email");
				int age				= rs.getInt("User_Age");
				String addr		= rs.getString("User_Addr");
				
				System.out.println(name + " " + email + " " + age + " " + addr);
			
			}
		}catch (SQLException e) {
			e.printStackTrace();
			System.out.println("Connecton Fail");
		}finally{
			try {
				if(conn != null) {conn.close(); }
			} catch (SQLException e) {e.printStackTrace();	}
			System.out.println("Connection Close");
		}
	}
	
	public static String[] getColumn()throws IOException{
		System.out.println("이름 이메일 나이 주소를 각각 슬래시(/)로 구분해서 입력해 주세요.");
		BufferedReader br = new BufferedReader(
				new InputStreamReader(System.in));
		String inputFromUser = br.readLine();
		String[] result = inputFromUser.split("/",4);
		
		return result;
		
	}
}

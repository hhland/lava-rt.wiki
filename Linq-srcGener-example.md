```package lava;

import java.io.File;
import java.io.IOException;
import java.sql.Connection;
import java.sql.SQLException;

import org.postgresql.Driver;
import org.postgresql.ds.PGSimpleDataSource;



import lava.rt.linq.sql.src.DataContextSrcGener;
import lava.rt.linq.sql.src.MySQLDataContextSrcGener;
import lava.rt.linq.sql.src.PostgreSQLDataContextSrcGener;
import lava.vo.RenrenAdminDataContext;
import lava.vo.RenrenAdminDataContextBase;
import lava.vo.RenrenAdminDataContextImpl;

public class DataContextSrcMain {

	
	
	public static void main(String[] args) throws SQLException, IOException {
		// TODO Auto-generated method stub
		    
//		    MysqlDataSource dataSource=new MysqlDataSource();
//		    dataSource.setUrl("jdbc:mysql://172.16.100.37:3306/gulimall-admin?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai");
//		    dataSource.setUser("lava");
//		    dataSource.setPassword("0000");
		
		PGSimpleDataSource dataSource=new PGSimpleDataSource();
	    dataSource.setUrl("jdbc:postgresql://localhost:5432/renren_admin");
	    dataSource.setUser("postgres");
	    dataSource.setPassword("1212");
		   Connection connection=dataSource.getConnection();
		
		    //根据数据库类型选择对应SrcGener
			DataContextSrcGener srcGener=new PostgreSQLDataContextSrcGener(connection);
		
			//指定生成src的根本目录
			String projectDir="G:\\git\\renren-fast\\src\\test\\java\\";
			
			//在src里创建接口和抽象类，如下面的 RenrenAdminDataContext（接口），RenrenAdminDataContextBase（基类），不用添加任何内容
	
			//方案1
			//先生成接口src
			srcGener.saveIntfSrcTo(DataContextSrcGener.getFile(projectDir, RenrenAdminDataContext.class), RenrenAdminDataContext.class, "gulimall-admin");
			//再生成抽象类
			srcGener.saveBaseSrcTo(RenrenAdminDataContext.class, DataContextSrcGener.getFile(projectDir, RenrenAdminDataContextBase.class), RenrenAdminDataContextBase.class, "gulimall-admin");
			
			//方案2  简易直接生成接口和基类
	        srcGener.saveAllTo(projectDir,RenrenAdminDataContext.class,RenrenAdminDataContextBase.class,"gulimall-admin");
	}

}
```

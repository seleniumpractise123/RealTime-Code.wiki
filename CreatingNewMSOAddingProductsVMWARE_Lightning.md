package REALTIMESCENARIOS;

import java.text.SimpleDateFormat;
import java.time.Duration;
import java.util.Date;
import java.util.Iterator;
import java.util.Set;

import javax.swing.text.TabableView;

import org.openqa.selenium.By;
import org.openqa.selenium.JavascriptExecutor;
import org.openqa.selenium.Keys;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.interactions.Actions;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

public class CreatingNewMSOAddingProductsVMWARE_Lightning {

	static WebDriver driver;
	//static WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(15));
	public static void main(String[] args) throws InterruptedException {
		// TODO Auto-generated method stub
		driver = new ChromeDriver();
		driver.get("https://myvmware-stg.workspaceair.com/catalog-portal/ui#/app-favorite");
		driver.manage().window().maximize();
		Actions actions = new Actions(driver);
		JavascriptExecutor js = (JavascriptExecutor) (driver);
		String title = driver.getTitle();
		
		System.out.println("Title of the current URL:::"+ title);
		//Entering Username and click Next button
		Thread.sleep(5000);
		//Entering Username
		By UsernameLoc = By.xpath("//input[@id='userInput' and @name='username']");
		doElementWait(UsernameLoc, 5);
		doElementHighlight(driver.findElement(UsernameLoc));
		doElementWait(UsernameLoc, 5).sendKeys("nashok@vmware.com");
		
		//Clicking sign in button
		By signLoc = By.id("userNameFormSubmit");
		doElementWait(signLoc, 5);
		doElementHighlight(driver.findElement(signLoc));
		doElementWait(signLoc, 5).click();
		
		//sleeping time
		/* Thread.sleep(5000);
		 Thread.sleep(5000);
		 Thread.sleep(5000);
		 Thread.sleep(5000);
		 Thread.sleep(5000);
		 Thread.sleep(5000);
		 Thread.sleep(5000);
		 Thread.sleep(5000);
		 Thread.sleep(5000);
		 Thread.sleep(5000);
		 Thread.sleep(5000);
		 Thread.sleep(5000); */
		 
		 for(int i=0;i<=11;i++) {
			 Thread.sleep(5000);
		 }
		
		//Selecting VMSTAR QA5 app
		 By Qa5IconClickLoc = By.xpath("//span[text()='VMStar - QA5']/parent::span/parent::button[@class='app-launcher-area' and @aria-label='Launch VMStar - QA5 app']");
		 doElementWait(Qa5IconClickLoc, 5);
	     doElementHighlight(driver.findElement(Qa5IconClickLoc));
	     doElementWait(Qa5IconClickLoc, 5).click();
	     
	   //Use Get window handle method
			//parent(driver) + child windows
				Set<String> handle = driver.getWindowHandles();
				Iterator<String> it = handle.iterator();
				String ParentWindowId = it.next();
				System.out.println("Parent Window ID:---" + ParentWindowId);
				String ChildWindowId = it.next();
				System.out.println("Child Window ID:---" + ChildWindowId);
				
				driver.switchTo().window(ChildWindowId);
				System.out.println("Printing Current URL of the Page:===" + driver.getCurrentUrl());
				
				//Selecting Opportunity tab
				Thread.sleep(5000);
				Thread.sleep(5000);
				Thread.sleep(5000);
				Thread.sleep(5000);
				By OpportunityTabLoc = By.xpath("//span[text()='Opportunities']/parent::a[contains(@href,'/Opportunity/home') and @title='Opportunities']");
			     doElementHighlight(driver.findElement(OpportunityTabLoc));
			     //doElementWait(OpportunityTabLoc, 15);
			     actions.moveToElement(driver.findElement(OpportunityTabLoc)).click().build().perform();
			     
			   //Clicking New button
			     Thread.sleep(5000);
				 
				 WebElement newbuttononOppEle = driver.findElement(By.xpath("//a[@title='New' and @class='forceActionLink']"));
				 js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",newbuttononOppEle);
				 newbuttononOppEle.click();
			     
			   //Selecting MSO Opportunity record type
				 //Thread.sleep(5000);
			     By recordTypeLoc = By.xpath("//span[text()='Managed Sales Opportunity (MSO)']");
			     doElementWait(recordTypeLoc, 20);
			     doElementHighlight(driver.findElement(recordTypeLoc));
			     doElementWait(recordTypeLoc, 20).click();
			     
			   //Clicking Next button
			   //Clicking New button
				 //Thread.sleep(5000);
				 
				 By ClickingNextbuttonLoc = By.xpath("//button[text()='Next']");
				 doElementWait(ClickingNextbuttonLoc, 10);
			     doElementHighlight(driver.findElement(ClickingNextbuttonLoc));
			     doElementWait(ClickingNextbuttonLoc, 10).click();
			     
			   //Selecting Account name
			     Thread.sleep(5000);
			     Thread.sleep(5000);
			     //actions.moveToElement(driver.findElement(By.xpath("//a[text()='Advantis Real Estate Services']"))).click().build().perform();
			     driver.findElement(By.xpath("(//input[@type='search' and @part='input' and @class='slds-input'])[2]")).sendKeys("Advantis Real Estate Services");
			     actions.sendKeys(Keys.ENTER).build().perform();
			     Thread.sleep(5000);
			     Thread.sleep(5000);
			     Thread.sleep(5000);
			     
			     js.executeScript("arguments[0].click()", driver.findElement(By.xpath("//a[text()='Advantis Real Estate Services']/parent::lightning-formatted-url/parent::div/parent::span/parent::lightning-primitive-cell-factory/parent::th/preceding-sibling::td/child::lightning-primitive-cell-checkbox/child::span/child::input[@type='radio']")));
			     
			     
			   //Clicking Next button
			     Thread.sleep(5000);
			     Thread.sleep(5000);
			     WebElement ClickingNextEle = driver.findElement(By.xpath("(//button[@type='button' and contains(@class,'slds-button_brand')])[2]"));
			     doElementHighlight(ClickingNextEle);
			     js.executeScript("arguments[0].click()", ClickingNextEle);
			     
			     Thread.sleep(5000);
			     Thread.sleep(5000);
			     Thread.sleep(5000);
			     Thread.sleep(5000);
			   //Selecting Contact name
			     Thread.sleep(5000);
			     Thread.sleep(5000);
				 By ContactSelectLoc = 
			   By.xpath("//a[text()='Advantis Real Estate Services']/parent::lightning-formatted-url/parent::div/parent::span/parent::lightning-primitive-cell-factory/parent::th/preceding-sibling::td/child::lightning-primitive-cell-checkbox/child::span/child::input[@type='radio']");
				js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
						driver.findElement(ContactSelectLoc));
				js.executeScript("arguments[0].click()", driver.findElement(By.xpath("//a[text()='Advantis Real Estate Services']/parent::lightning-formatted-url/parent::div/parent::span/parent::lightning-primitive-cell-factory/parent::th/preceding-sibling::td/child::lightning-primitive-cell-checkbox/child::span/child::input[@type='radio']")));
			     
			    
				//Clicking Next button

				Thread.sleep(5000);
				 WebElement ClickingConNextEle = 
			   driver.findElement(By.xpath("(//button[@type='button' and contains(@class,'slds-button_brand')])[2]"));
				 
				js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
						ClickingConNextEle);
				//ClickingConNextEle.click();
				js.executeScript("arguments[0].click()", ClickingConNextEle);
				
				//Selecting Close Date

				// Attaching Date and time to the account name
				Thread.sleep(5000);
				Thread.sleep(5000);
		         Date date = new Date();
		         SimpleDateFormat sdf = new SimpleDateFormat("MM-dd-yyyy");
		         String formattedDate = sdf.format(date);
		         //StringBuffer nameEle = new StringBuffer().append("")
		 		        
				 WebElement SelectingCloseDateEle = 
			   driver.findElement(By.xpath("//input[@name='Close_Date' and @part='input' and @type='text']"));
				WebDriverWait wait7 = new WebDriverWait(driver, Duration.ofSeconds(10));
				js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
						SelectingCloseDateEle);
				SelectingCloseDateEle.sendKeys("formattedDate");
				 
				//Selecting Is Partner Deal Value

				Thread.sleep(5000);
				Thread.sleep(5000);
				WebElement isPartnerDealSelectOpEle = 
			   driver.findElement(By.xpath("//span[text()='No']/parent::lightning-formatted-rich-text/parent::span/parent::label/parent::span/child::input[@type='radio']"));
				
				js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
						isPartnerDealSelectOpEle);
			
				js.executeScript("arguments[0].click()", isPartnerDealSelectOpEle);
				 
				//Clicking Next button

				Thread.sleep(5000);
				 WebElement ClickingDealNextEle = 
			   driver.findElement(By.xpath("(//button[@type='button' and contains(@class,'slds-button_brand')])[2]"));
				 
				js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
						ClickingDealNextEle);
				js.executeScript("arguments[0].click()", ClickingDealNextEle);
				 
				//providing Opportunity Name

				Thread.sleep(5000);
				Thread.sleep(5000);
				 WebElement OppNameEle = 
			   driver.findElement(By.xpath("//input[@name='Opportunity_Name' and @part='input']"));
				 
				
				js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
						OppNameEle);
				OppNameEle.sendKeys("Creating_MSO_Opp_Through_Naveen_Selenium_Automation");
				 
				//Clicking Next button

				Thread.sleep(5000);
				 WebElement ClickingOppNextEle = 
			   driver.findElement(By.xpath("(//button[@type='button' and contains(@class,'slds-button_brand')])[2]"));
				js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
						ClickingOppNextEle);
				 
				js.executeScript("arguments[0].click()", ClickingOppNextEle);
				 
	}
	public static void doElementHighlight(WebElement locator) {
		JavascriptExecutor js = (JavascriptExecutor) (driver);
		js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
		locator);

		}
	
	public static WebElement doElementWait(By locator, int timeOut) {
		WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(timeOut));
		return wait.until(ExpectedConditions.visibilityOfElementLocated(locator));

		}

}

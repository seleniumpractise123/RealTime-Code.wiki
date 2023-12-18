package REALTIMESCENARIOS;

import java.text.SimpleDateFormat;
import java.time.Duration;
import java.util.Date;
import java.util.Iterator;
import java.util.Set;

import org.openqa.selenium.By;
import org.openqa.selenium.JavascriptExecutor;
import org.openqa.selenium.Keys;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.interactions.Actions;
import org.openqa.selenium.support.ui.WebDriverWait;

public class AddingProductsAndChangingStageToMSO_VMWARE {

	static WebDriver driver;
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
				WebElement UsernameEle = driver.findElement(By.xpath("//input[@id='userInput' and @name='username']"));
				 js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",UsernameEle);
				 UsernameEle.sendKeys("nashok@vmware.com");
				
				//Clicking sign in button
				WebElement signEle = driver.findElement(By.id("userNameFormSubmit"));
				js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",signEle);
				signEle.click();
				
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
				 WebElement Qa5IconClickEle = driver.findElement(By.xpath("//span[text()='VMStar - QA5']/parent::span/parent::button[@class='app-launcher-area' and @aria-label='Launch VMStar - QA5 app']"));
				 js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",Qa5IconClickEle);
				 Qa5IconClickEle.click();
			     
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
						WebElement OpportunityTabEle = driver.findElement(By.xpath("//span[text()='Opportunities']/parent::a[contains(@href,'/Opportunity/home') and @title='Opportunities']"));
						js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",OpportunityTabEle);
					     actions.moveToElement(OpportunityTabEle).click().build().perform();
					     
					   //Clicking New button
					     Thread.sleep(5000);
						 
						 WebElement newbuttononOppEle = driver.findElement(By.xpath("//a[@title='New' and @class='forceActionLink']"));
						 js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",newbuttononOppEle);
						 newbuttononOppEle.click();
					     
					   //Selecting MSO Opportunity record type
						 Thread.sleep(5000);
						 Thread.sleep(5000);
					     WebElement recordTypeEle = driver.findElement(By.xpath("//span[text()='Managed Sales Opportunity (MSO)']"));
					     js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",recordTypeEle);
					     recordTypeEle.click();
					     
					   //Clicking Next button
					   //Clicking New button
						 //Thread.sleep(5000);
						 
						 WebElement ClickingNextbuttonEle = driver.findElement(By.xpath("//button[text()='Next']"));
						 js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",ClickingNextbuttonEle);
						 ClickingNextbuttonEle.click();
					     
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
					     //doElementHighlight(ClickingNextEle);
					     js.executeScript("arguments[0].click()", ClickingNextEle);
					     
					     Thread.sleep(5000);
					     Thread.sleep(5000);
					     Thread.sleep(5000);
					     Thread.sleep(5000);
					   //Selecting Contact name
					     Thread.sleep(5000);
					     Thread.sleep(5000);
						 WebElement ContactSelectEle = 
					   driver.findElement(By.xpath("//a[text()='Advantis Real Estate Services']/parent::lightning-formatted-url/parent::div/parent::span/parent::lightning-primitive-cell-factory/parent::th/preceding-sibling::td/child::lightning-primitive-cell-checkbox/child::span/child::input[@type='radio']"));
						js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
								ContactSelectEle);
						js.executeScript("arguments[0].click()", ContactSelectEle);
					     
					    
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
				         
						 WebElement SelectingCloseDateEle = 
					   driver.findElement(By.xpath("//input[@name='Close_Date' and @part='input' and @type='text']"));
						WebDriverWait wait7 = new WebDriverWait(driver, Duration.ofSeconds(10));
						js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
								SelectingCloseDateEle);
						SelectingCloseDateEle.sendKeys("12152023");
						 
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
						Date date = new Date();
				           SimpleDateFormat sdf = new SimpleDateFormat("dd-MM-yyyy hh:mm:ss");
				           String formattedDate = sdf.format(date);
				           System.out.println(formattedDate);

				           StringBuffer nameEle = new StringBuffer().append("Creating_MSO_Opp_Through_Selenium_Automation")
				        .append(":").append(formattedDate);
						 WebElement OppNameEle = 
					   driver.findElement(By.xpath("//input[@name='Opportunity_Name' and @part='input']"));
						 
						
						js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
								OppNameEle);
						OppNameEle.sendKeys(nameEle);
						 
						//Clicking Next button

						Thread.sleep(5000);
						 WebElement ClickingOppNextEle = 
					   driver.findElement(By.xpath("(//button[@type='button' and contains(@class,'slds-button_brand')])[2]"));
						js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
								ClickingOppNextEle);
						 
						js.executeScript("arguments[0].click()", ClickingOppNextEle);
						
						Thread.sleep(25000);
						//Changing Stage from 01 - Discovery to 02 - Qualified
						//parent(driver) + child windows
						
						Set<String> firstWindowhandle = driver.getWindowHandles();
						Iterator<String> secondWindowit = firstWindowhandle.iterator();
						String firstWindowId = secondWindowit.next();
						System.out.println("Parent Window ID:---" + firstWindowId);
						String secondWindowId = secondWindowit.next();
						System.out.println("Child Window ID:---" + secondWindowId);
						String thirdWindowId = secondWindowit.next();
						System.out.println("3rd Child Window ID:---" + thirdWindowId);
						
						driver.switchTo().window(thirdWindowId);
						System.out.println("Printing Current URL of the Page:===" + driver.getCurrentUrl());
						
						Thread.sleep(10000);
						
						//Clicking Products tab
						WebElement productsTabEle = driver.findElement(By.xpath("//li[@title='Products' and @data-label='Products']//a[text()='Products']"));
						js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",productsTabEle);
					    actions.moveToElement(productsTabEle).click().build().perform();
					    
					    //Adding Subscription Product
					    Thread.sleep(10000);
					    WebElement clickAddbuttonOnProductTabEle = driver.findElement(By.xpath("//lightning-button[@slot='actions' and @variant='neutral']/button[text()='Add']"));
					    js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",clickAddbuttonOnProductTabEle);
					    clickAddbuttonOnProductTabEle.click();
					    
					    //Providing product name on search and pressing enter 
					    WebElement searchfieldEle = driver.findElement(By.xpath("//input[@name='enter-search' and@type='search' ]"));
					    js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",searchfieldEle);
					    searchfieldEle.sendKeys("NSX");
					    actions.sendKeys(Keys.ENTER).build().perform();
					    
					    Thread.sleep(10000);
					    
						
						
						
						
						

	}

}

//Rough work
/Moving stage from 02 - Qualified to 03 - Validate
						
						WebElement validatestageProgressionEle = driver.findElement(By.xpath("//span[text()='Mark Stage as Complete']"));
						js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
								validatestageProgressionEle);
						js.executeScript("arguments[0].click()", validatestageProgressionEle);
						//Clicking Done button Edit Dependencies page
						Thread.sleep(5000);
						WebElement validatedonebuttonclickEle = driver.findElement(By.xpath("Edit Dependencies"));
						js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
								validatedonebuttonclickEle);
						validatedonebuttonclickEle.click();
						
						//Moving stage from 03 - validate to 04 - Design
						WebElement beforeDesignstageProgressionEle = driver.findElement(By.xpath("//span[text()='Mark Stage as Complete']"));
						js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
								beforeDesignstageProgressionEle);
						js.executeScript("arguments[0].click()", beforeDesignstageProgressionEle);
						
						WebElement buyingProgramEle = driver.findElement(By.xpath("//button[@type='button' and @role='combobox' and contains(@aria-label,'Buying Program')]//span"));
						js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
								buyingProgramEle);
				          js.executeScript("arguments[0].click()", buyingProgramEle);
				          Thread.sleep(5000);
				          actions.sendKeys(Keys.DOWN).build().perform();
				          actions.sendKeys(Keys.ENTER).build().perform();
				          actions.sendKeys(Keys.ENTER).build().perform();
				          actions.sendKeys(Keys.ENTER).build().perform();
				          actions.sendKeys(Keys.ENTER).build().perform();
				          actions.sendKeys(Keys.ENTER).build().perform();
				          actions.sendKeys(Keys.ENTER).build().perform();
				          actions.sendKeys(Keys.ENTER).build().perform();
				          Thread.sleep(5000);
				          
				          WebElement deploymentCountryEle = driver.findElement(By.xpath("//button[@type='button' and @role='combobox' and contains(@aria-label,'Deployment Outside Lead Country?')]//span"));
							js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
									deploymentCountryEle);
					          js.executeScript("arguments[0].click()", deploymentCountryEle);
					          Thread.sleep(5000);
					          actions.sendKeys(Keys.DOWN).build().perform();
					          actions.sendKeys(Keys.ENTER).build().perform();
					          actions.sendKeys(Keys.ENTER).build().perform();
					          actions.sendKeys(Keys.ENTER).build().perform();
					          Thread.sleep(5000);
					          
					          //Filing values Outcome and Benefit fields
					          WebElement outcomeandBenifitEle = driver.findElement(By.xpath("(//div[contains(@class,'textarea-container')]//textarea)[3]"));
								js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
										outcomeandBenifitEle);
								outcomeandBenifitEle.sendKeys("Test");
								Thread.sleep(5000);
								
							 //Filling values to Budget Ownership
								 WebElement budgetEle = driver.findElement(By.xpath("(//div[contains(@class,'textarea-container')]//textarea)[4]"));
									js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
											budgetEle);
									budgetEle.sendKeys("Test");
									Thread.sleep(5000);
									
									//Clicking Done button Edit Dependencies page
									Thread.sleep(5000);
									WebElement designdonebuttonclickEle = driver.findElement(By.xpath("Edit Dependencies"));
									js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
											designdonebuttonclickEle);
									designdonebuttonclickEle.click();
									//Clicking Mark Stage as Completed button
									WebElement designstageProgressionEle = driver.findElement(By.xpath("//span[text()='Mark Stage as Complete']"));
									js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
											designstageProgressionEle);
									js.executeScript("arguments[0].click()", designstageProgressionEle);
						
				          

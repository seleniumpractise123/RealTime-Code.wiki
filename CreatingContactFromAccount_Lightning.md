package REALTIMESCENARIOS;

import java.text.SimpleDateFormat;
import java.time.Duration;
import java.util.Date;

import org.openqa.selenium.By;
import org.openqa.selenium.JavascriptExecutor;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.interactions.Actions;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

public class CreatingContactFromAccount_Lightning {

	static WebDriver driver;
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		

		// Login into SFDC page
		driver = new ChromeDriver();
		driver.get("https://login.salesforce.com");
		// Maximizing the window
		driver.manage().window().maximize();
		//JavascriptExecutor js = (JavascriptExecutor) (driver);
		Actions actions = new Actions(driver);
		String pgTitle = driver.getTitle();
		System.out.println("Current Page Title: " + pgTitle);
		System.out.println(driver.getCurrentUrl());
		// Highlighting the element or field
		// username field highlight
		// Entering login details
		By username = By.id("username");
		WebElement usernameHih = doElementWait(username, 5);
		doElementHighlight(usernameHih);
		doElementWait(username, 5).sendKeys("salesforcecertifiedlearner@gmail.com");

		// password field highlight
		By PWD = By.id("password");
		WebElement pwdHi = doElementWait(PWD, 0);
		doElementHighlight(pwdHi);
		doElementWait(PWD,0).sendKeys("myLovelyFamily$*143567");

		// Login click button highlight
		By loginBtn = By.id("Login");
		WebElement loginBthHig = doElementWait(loginBtn, 5);
		doElementHighlight(loginBthHig);
		doElementWait(loginBtn, 5).click();

		// Checking Verification if browser cookies are cleared
		// WebElement clickVerifyBtn = driver.findElement(By.id("save"));
		// js.executeScript("arguments[0].setAttribute('style', 'background: yellow;
		// border: 2px solid red;');",clickVerifyBtn);
		// clickVerifyBtn.click();
		// Thread.sleep(3000);
		// Clicking Launch app icon

		By appLanchLocator = By.xpath("((//span[text()='App Launcher']/preceding-sibling::div[@class='slds-icon-waffle'])/div)[5]");
		WebElement appLocHigh = doElementWait(appLanchLocator, 10);
		doElementHighlight(appLocHigh);
		doElementWait(appLanchLocator, 10).click();
		//appIconEle.click();
		// Entering Sales app name in search box
		// Alert alert = driver.switchTo().alert();
		// String alertText = alert.getText();
		// System.out.println(alertText);
		// alert.accept();
		// Actions action = new Actions(driver);
		// action.click().build().perform();
		//Thread.sleep(5000);

		By proKeyLocator = By.xpath("//input[contains(@type,'search') and contains(@class,'slds-input')]");
		WebElement keyProvidingHig = doElementWait(proKeyLocator, 5);
		doElementHighlight(keyProvidingHig);
		doElementWait(proKeyLocator, 7).sendKeys("Sales");

		// Selecting Sales app and click on it.
		         By salesLocatorClick = By.xpath(
		"(//a[contains(@class,'al-menu-item') and contains(@data-label,'Sales')]//p[@class='slds-truncate'])[last()]");
		WebElement salesappClickHigh = doElementWait(salesLocatorClick, 10);
		doElementHighlight(salesappClickHigh);
		doElementWait(salesLocatorClick, 3).click();

		// Selecting Account Tab
		    By clickAccountTab = By.xpath("//span[text()='Accounts']/parent::a[contains(@href,'/Account/home')]");
		    WebElement clickAccountTabEle = doElementWait(clickAccountTab, 5);
		             doElementHighlight(clickAccountTabEle);
		               actions.moveToElement(clickAccountTabEle).click().build().perform();
		               
		            // Clicking New Button
		             By newbuttonClick = By.className("forceActionLink");
		            WebElement clickingNewBtnEle = doElementWait(newbuttonClick, 5);
		            doElementHighlight(clickingNewBtnEle);
		            doElementWait(newbuttonClick, 5).click();
		            
		         // Attaching Date and time to the account name
		           Date date = new Date();
		           SimpleDateFormat sdf = new SimpleDateFormat("dd-MM-yyyy hh:mm:ss");
		           String formattedDate = sdf.format(date);
		           System.out.println(formattedDate);

		           StringBuffer nameEle = new StringBuffer().append("Test_Checking_Account_Through_Selenium_Automation")
		        .append(":").append(formattedDate);
		      // Filling Account details form
		  // Account Name
		           By accName = By.xpath("//input[@class='slds-input' and @type='text' and @name='Name']");
		           WebElement accNameEle = doElementWait(accName, 5);
		          doElementHighlight(accNameEle);
		          doElementWait(accName, 5).sendKeys(nameEle);
		          
		          //Filling Account Number field
		          String text = null;
		  for (int i = 0; i < 30; i++) {
		  text = "Acc-00" + i;
		  }
		  StringBuffer numberEle = new StringBuffer().append(text);
		  By accNumber = By.xpath("//input[@class='slds-input' and @name='AccountNumber']");
		  WebElement accNumberEle = doElementWait(accNumber, 5);
		        doElementHighlight(accNumberEle);
		        doElementWait(accNumber, 5).sendKeys(numberEle);
		      
		      /*
		     // Providing values to Rating field
		          By ratingloc = By.xpath("//span[text()='Hot']");
		          WebElement ratingEle = doElementWait(ratingloc, 10);
		          doElementHighlight(ratingEle);
		          //actions.moveToElement(doElementWait(ratingloc, 10)).click().build().perform();  
		          doElementWait(ratingloc, 10).click();
		     */    
		    
		     // Providing values to Phone number
		        By phonenum = By.xpath("//input[@class='slds-input' and @type='text' and @name='Phone']");
		        WebElement phonenumEle = doElementWait(phonenum, 5);
		        doElementHighlight(phonenumEle);
		        doElementWait(phonenum, 5).sendKeys("9876543234");
		        
		     //Entering Values to Number of Employees field
		        By noofEmpLoc = By.xpath("//input[@class='slds-input' and @type='text' and @name='NumberOfEmployees']");
		        WebElement noofEmpLocEle = doElementWait(noofEmpLoc, 5);
		        doElementHighlight(noofEmpLocEle);
		        doElementWait(noofEmpLoc, 5).sendKeys("200");
		        
		     // Entering value to AnnualRevenue field
		        By annrevuLoc = By.xpath("//input[@class='slds-input' and @type='text' and @name='AnnualRevenue']");
		        WebElement annrevuEle = doElementWait(annrevuLoc, 5);
		        doElementHighlight(annrevuEle);
		        doElementWait(annrevuLoc, 5).sendKeys("3500");
		        
		     // Entering Values to number of location field
		        By numofLoc = By.xpath("//input[@class='slds-input' and @type='text' and @name='NumberofLocations__c']");
		        WebElement numofLocEle = doElementWait(numofLoc, 5);
		        doElementHighlight(numofLocEle);
		        doElementWait(numofLoc, 5).sendKeys("150");
		        
		      //Entering Values to BillingStreet field
		        By billingstreetLoc = By.xpath("(//textarea[@class='slds-textarea'])[last()-(last()-1)]");
		        WebElement billingstreetEle = doElementWait(billingstreetLoc, 5);
		        doElementHighlight(billingstreetEle);
		        doElementWait(billingstreetLoc, 5).sendKeys("225 W WILSON AVE");
		        
		      //Entering Values to Billing City field
		        By billingcityLoc = By.xpath("//input[@class='slds-input' and @name='Billing_City_c__c']");
		        WebElement billingcityEle = doElementWait(billingcityLoc, 5);
		        doElementHighlight(billingcityEle);
		        doElementWait(billingcityLoc, 5).sendKeys("Glendale");

		      //Entering Values to Billing State field
		        By billingstateLoc = By.xpath("//input[@class='slds-input' and @name='Billing_State_c__c']");
		        WebElement billingstateEle = doElementWait(billingstateLoc, 5);
		        doElementHighlight(billingstateEle);
		        doElementWait(billingstateLoc, 5).sendKeys("California");
		      
		      //Entering Values to Billing Country field
		        By billingcountryLoc = By.xpath("//input[@class='slds-input' and @name='Billing_Country_c__c']");
		        WebElement billingcountryEle = doElementWait(billingcountryLoc, 5);
		        doElementHighlight(billingcountryEle);
		        doElementWait(billingcountryLoc, 5).sendKeys("United States");
		       
		      //Entering Values to Billing pincode field
		        By billingpinLoc = By.xpath("//input[@class='slds-input' and @name='Billing_Pincode__c']");
		        WebElement billingpinEle = doElementWait(billingpinLoc, 5);
		        doElementHighlight(billingpinEle);
		        doElementWait(billingpinLoc, 5).sendKeys("91203");

		      //Entering Values to Shipping Street field
		        By shippingstreetLoc = By.xpath("(//textarea[@class='slds-textarea'])[last()-(last()-2)]");
		        WebElement shippingstreetEle = doElementWait(shippingstreetLoc, 5);
		        doElementHighlight(shippingstreetEle);
		        doElementWait(shippingstreetLoc, 5).sendKeys("225 W WILSON AVE");
		        
		      //Entering Values to Shipping City field
		        By shippingcityLoc = By.xpath("//input[@class='slds-input' and @name='Shipping_City_c__c']");
		        WebElement shippingcityEle = doElementWait(shippingcityLoc, 5);
		        doElementHighlight(shippingcityEle);
		        doElementWait(shippingcityLoc, 5).sendKeys("Glendale");

		      //Entering Values to Shipping State field
		        By shppingstateLoc = By.xpath("//input[@class='slds-input' and @name='Shipping_State_c__c']");
		        WebElement shippingstateEle = doElementWait(shppingstateLoc, 5);
		        doElementHighlight(shippingstateEle);
		        doElementWait(shppingstateLoc, 5).sendKeys("California");
		      
		      //Entering Values to Shipping Country field
		        By shippingcountryLoc = By.xpath("//input[@class='slds-input' and @name='Shipping_Country_c__c']");
		        WebElement shippingcountryEle = doElementWait(shippingcountryLoc, 5);
		        doElementHighlight(shippingcountryEle);
		        doElementWait(shippingcountryLoc, 5).sendKeys("United States");
		       
		      //Entering Values to Shipping pincode field
		        By shippingpinLoc = By.xpath("//input[@class='slds-input' and @name='Shipping_Zipcode_c__c']");
		        WebElement shippingpinEle = doElementWait(shippingpinLoc, 5);
		        doElementHighlight(shippingpinEle);
		        doElementWait(shippingpinLoc, 5).sendKeys("91203");
		        
		        //Entering value to Expiration date field
		        Date date1 = new Date();
		        SimpleDateFormat sdf1 = new SimpleDateFormat("MM/dd/yyyy");
		        String formattedDate1 = sdf1.format(date1);
		        By slaexpireLoc = By.xpath("//input[@class='slds-input' and @type='text' and @name='SLAExpirationDate__c']");
		        WebElement slaexpireEle = doElementWait(slaexpireLoc, 5);
		        doElementHighlight(slaexpireEle);
		        doElementWait(slaexpireLoc, 5).sendKeys(formattedDate1);
		        
		       // Providing values to Description field
		       By descriptionLoc = By.xpath("(//textarea[@class='slds-textarea'])[last()]");
		       WebElement descriEle = doElementWait(descriptionLoc, 5);
		       doElementHighlight(descriEle);
		       doElementWait(descriptionLoc, 5).sendKeys("This account is created as part of Selenium Automation");
		       
		      // Clicking Save button
		       By clickingSaveBtnLoc = By.xpath("//button[@type='button' and @name='SaveEdit']");
		       WebElement clickingSaveBtnEle = doElementWait(clickingSaveBtnLoc, 5);
		       doElementHighlight(clickingSaveBtnEle);
		       doElementWait(clickingSaveBtnLoc, 5).click();
		       
		      // Clicking Detail tab
		         By detailTabLoc = By.xpath("//a[@data-tab-value='detailTab']");
		         WebElement detailTabEle = doElementWait(detailTabLoc, 5);
		         doElementHighlight(detailTabEle);
		         actions.moveToElement(doElementWait(detailTabLoc, 5)).click().build().perform(); 
		         
		    //Navigate to Related Tab
		      // Clicking Related tab
		         By RelatedTabLoc = By.xpath("//a[@data-tab-value='relatedListsTab']");
		         WebElement RelatedTabEle = doElementWait(RelatedTabLoc, 5);
		         doElementHighlight(RelatedTabEle);
		         actions.moveToElement(doElementWait(RelatedTabLoc, 5)).click().build().perform(); 
		         
			  // Clicking New button on contacts related list
			         By RelatedcontactNewLoc = By.xpath("//button[@name='NewContact' and @type='button']");
			         WebElement RelatedcontactNewEle = doElementWait(RelatedcontactNewLoc, 5);
			         doElementHighlight(RelatedcontactNewEle);
			         //actions.moveToElement(doElementWait(RelatedcontactNewLoc, 5)).click().build().perform(); 
			         doElementWait(RelatedcontactNewLoc, 5).click();
			         
			       //Filling Details
						//Providing value to first name field
			         String text1= null;
					  for (int i = 0; i < 30; i++) {
					  text1 = "Test" + i;
					  }
					  StringBuffer firstNamestapp = new StringBuffer().append(text1);
			            By firstNameLoc = By.xpath("//input[@name='firstName' and @placeholder='First Name']");
			            WebElement firstNameEle = doElementWait(firstNameLoc, 5);
				        doElementHighlight(firstNameEle);
				        doElementWait(firstNameLoc, 5).sendKeys(firstNamestapp);
				       
				       //Providing Values to Last Name field
				        Date conDate = new Date();
						SimpleDateFormat conSdf = new SimpleDateFormat("dd-MM-yyyy hh:mm:ss");
						String conFormattedDate = conSdf.format(conDate);
						System.out.println(conFormattedDate);

						StringBuffer lastNameEle = new StringBuffer().append("Checking_Account_Through_Selenium_Automation")
								.append(":").append(conFormattedDate);
						By lastNameLoc = By.xpath("//input[@name='lastName' and @placeholder='Last Name']");
						WebElement lastNameEle1 = doElementWait(lastNameLoc, 5);
				        doElementHighlight(lastNameEle1);
				        doElementWait(lastNameLoc, 5).sendKeys(lastNameEle);
				        
				       
				        //Providing values to title field
				        By titleLoc = By.xpath("//input[@name='Title' and @type='text']");
				        WebElement titleEle = doElementWait(titleLoc, 5);
				        doElementHighlight(titleEle);
				        doElementWait(titleLoc, 5).sendKeys("Automation Tester");
				        
				        //Providing value to Department field
				        By DepartLoc = By.xpath("//input[@name='Department' and @type='text']");
				        WebElement DepartEle = doElementWait(DepartLoc, 5);
				        doElementHighlight(DepartEle);
				        doElementWait(DepartLoc, 5).sendKeys("Testing Department");
				        
				        //Providing value to phone field
				        By phoneLoc = By.xpath("//input[@name='Phone' and @type='text']");
				        WebElement phoneEle = doElementWait(phoneLoc, 5);
				        doElementHighlight(phoneEle);
				        doElementWait(phoneLoc, 5).sendKeys("9876543234");
				        
				        //Providing values to Home field
				        By homeLoc = By.xpath("//input[@name='HomePhone' and @type='text']");
				        WebElement homeEle = doElementWait(homeLoc, 5);
				        doElementHighlight(homeEle);
				        doElementWait(homeLoc, 5).sendKeys("9876543234");
				        
				        //Providing values to mobile phone field
				        By mobilephoneLoc = By.xpath("//input[@name='MobilePhone' and @type='text']");
				        WebElement mobilephoneEle = doElementWait(mobilephoneLoc, 5);
				        doElementHighlight(mobilephoneEle);
				        doElementWait(mobilephoneLoc, 5).sendKeys("9876543234");
				        
				        //providing value to email field
				        String  emailfi= "testautomationcontact" + "@test.com";
				        By emailLoc = By.xpath("//input[@name='Email' and @type='text']");
				        WebElement emailEle = doElementWait(emailLoc, 5);
				        doElementHighlight(emailEle);
				        doElementWait(emailLoc, 5).sendKeys(emailfi);
				        
				        //Providing value to Birthday field
				        Date Birdate = new Date();
						SimpleDateFormat Birsdf = new SimpleDateFormat("MM/dd/yyyy");
						String BirformattedDate = Birsdf.format(Birdate);
						By birthLoc = By.xpath("//input[@name='Birthdate' and @type='text']");
						WebElement birthEle = doElementWait(birthLoc, 5);
				        doElementHighlight(birthEle);
				        doElementWait(birthLoc, 5).sendKeys(BirformattedDate);
				        
				        //Providing value to Mailstreet field
				        By mailingstreetLoc = By.xpath("(//div[contains(@class,'slds-grow textarea-container')]/textarea)[1]");
				        WebElement mailingstreetEle = doElementWait(mailingstreetLoc, 5);
				        doElementHighlight(mailingstreetEle);
				        doElementWait(mailingstreetLoc, 5).sendKeys("225 W WILSON AVE");
				        
				      //Entering Values to Mailing City field
				        By mallingcityLoc = By.xpath("//input[@class='slds-input' and @name='Mailing_City_c__c']");
				        WebElement maillingcityEle = doElementWait(mallingcityLoc, 5);
				        doElementHighlight(maillingcityEle);
				        doElementWait(mallingcityLoc, 5).sendKeys("Glendale");

				      //Entering Values to Mailing State field
				        By millingstateLoc = By.xpath("//input[@class='slds-input' and @name='Mailing_State_c__c']");
				        WebElement millingstateEle = doElementWait(millingstateLoc, 5);
				        doElementHighlight(millingstateEle);
				        doElementWait(millingstateLoc, 5).sendKeys("California");
				      
				      //Entering Values to Mailing Country field
				        By millingcountryLoc = By.xpath("//input[@class='slds-input' and @name='Mailing_Country_c__c']");
				        WebElement millingcountryEle = doElementWait(millingcountryLoc, 5);
				        doElementHighlight(millingcountryEle);
				        doElementWait(millingcountryLoc, 5).sendKeys("United States");
				       
				      //Entering Values to milling pincode field
				        By millingpinLoc = By.xpath("//input[@class='slds-input' and @name='Mailing_PostalCode_c__c']");
				        WebElement millingpinEle = doElementWait(millingpinLoc, 5);
				        doElementHighlight(millingpinEle);
				        doElementWait(millingpinLoc, 5).sendKeys("91203");
				        
				     //Providing values to Language field
				        By LangLoc = By.xpath("//input[@name='Languages__c' and @type='text']");
				        WebElement LangEle = doElementWait(LangLoc, 5);
				        doElementHighlight(LangEle);
				        doElementWait(LangLoc, 5).sendKeys("English");
				        
				     //Providing value to description field
				        By descLoc = By.xpath("(//div[contains(@class,'slds-grow textarea-container')]/textarea)[2]");
				        WebElement descEle = doElementWait(descLoc, 5);
				        doElementHighlight(descEle);
				        doElementWait(descLoc, 5).sendKeys("This Contact is created as part of Selenium automation");
				        
				   //Clicking Save button
				        By ConclickingSaveBtnLoc = By.xpath("//button[@type='button' and @name='SaveEdit']");
					       WebElement ConclickingSaveBtnEle = doElementWait(ConclickingSaveBtnLoc, 5);
					       doElementHighlight(ConclickingSaveBtnEle);
					       doElementWait(ConclickingSaveBtnLoc, 5).click();
					       
					      // Clicking Detail tab
					         By CondetailTabLoc = By.xpath("//a[@data-tab-value='detailTab']");
					         WebElement CondetailTabEle = doElementWait(CondetailTabLoc, 5);
					         doElementHighlight(CondetailTabEle);
					         actions.moveToElement(doElementWait(CondetailTabLoc, 5)).click().build().perform(); 
            
		      
		}

		public static WebElement doElementWait(By locator, int timeOut) {
		WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(timeOut));
		return wait.until(ExpectedConditions.visibilityOfElementLocated(locator));

		}

		public static void doElementHighlight(WebElement locator) {
		JavascriptExecutor js = (JavascriptExecutor) (driver);
		js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');",
		locator);

		}

}

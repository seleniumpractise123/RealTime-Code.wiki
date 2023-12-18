package REALTIMESCENARIOS;

import java.text.SimpleDateFormat;
import java.time.Duration;
import java.util.Date;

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

public class CreatingNewContactFromTabPersonal_Lightning {

	static WebDriver driver;
	public static void main(String[] args) throws InterruptedException {
		// TODO Auto-generated method stub

		 driver = new ChromeDriver();
		driver.get("https://login.salesforce.com");
		// Maximizing the window
		driver.manage().window().maximize();
		JavascriptExecutor js = (JavascriptExecutor) (driver);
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
		By contactTabLoc = By.xpath("//span[text()='Contacts']/parent::a[contains(@href,'/Contact/home')]");

		 WebElement clickContactTabEle = doElementWait(contactTabLoc, 5);
         doElementHighlight(clickContactTabEle);
           actions.moveToElement(doElementWait(contactTabLoc, 5)).click().build().perform();
		// Clicking New Button
		By clickContactNewLoc = By.xpath("//div[@title='New']/parent::a[@title='New']");
		WebElement clickContactNewEle = doElementWait(clickContactNewLoc, 5);
        doElementHighlight(clickContactNewEle);
        doElementWait(clickContactNewLoc, 5).click();

		// Filling Details
		// Providing value to first name field
		String text1 = null;
		for (int i = 0; i < 30; i++) {
			text1 = "Test" + i;
		}
		StringBuffer firstNamestapp = new StringBuffer().append(text1);
		By firstNameLoc = By.xpath("//input[@name='firstName' and @placeholder='First Name']");
		WebElement firstNameEle = doElementWait(firstNameLoc, 5);
		doElementHighlight(firstNameEle);
		doElementWait(firstNameLoc, 5).sendKeys("Test1");

		// Providing Values to Last Name field
		Date conDate = new Date();
		SimpleDateFormat conSdf = new SimpleDateFormat("dd-MM-yyyy hh:mm:ss");
		String conFormattedDate = conSdf.format(conDate);
		System.out.println(conFormattedDate);

		StringBuffer lastNameEle = new StringBuffer().append("Checking_Account_Through_Selenium_Automation").append(":")
				.append(conFormattedDate);
		By lastNameLoc = By.xpath("//input[@name='lastName' and @placeholder='Last Name']");
		WebElement lastNameEle1 = doElementWait(lastNameLoc, 5);
		doElementHighlight(lastNameEle1);
		doElementWait(lastNameLoc, 5).sendKeys(lastNameEle);
		
		//Providing values to Account Lookup
		By AccLookLoc = By.xpath("//input[contains(@placeholder,'Search Accounts') and @aria-haspopup='listbox']");
		WebElement AccLookEle = doElementWait(AccLookLoc, 5);
		doElementHighlight(AccLookEle);
		doElementWait(AccLookLoc, 5).sendKeys("Test");
		
		
		//Providing values to Account Lookup
				By AccLookselLoc = By.xpath("//span[contains(text(),'Show All Results for') and @class='slds-truncate']");
				WebElement AccLookselEle = doElementWait(AccLookselLoc, 5);
				doElementHighlight(AccLookselEle);
				doElementWait(AccLookselLoc, 5).click();
				
		//Selecting a account from lookup
			    By selectaccvalLoc = By.xpath("(//a[text()='Account Name']/parent::th/parent::tr/parent::thead/following-sibling::tbody//a[contains(@title,'Test_Checking_Account_Through_Selenium')])[2]");
			    WebElement selectaccvalEle = doElementWait(selectaccvalLoc, 5);
				doElementHighlight(selectaccvalEle);
				doElementWait(selectaccvalLoc, 5);
				doElementWait(selectaccvalLoc, 5).click();
		

		// Providing values to title field
		By titleLoc = By.xpath("//input[@name='Title' and @type='text']");
		WebElement titleEle = doElementWait(titleLoc, 5);
		doElementHighlight(titleEle);
		doElementWait(titleLoc, 5).sendKeys("Automation Tester");

		// Providing value to Department field
		By DepartLoc = By.xpath("//input[@name='Department' and @type='text']");
		WebElement DepartEle = doElementWait(DepartLoc, 5);
		doElementHighlight(DepartEle);
		doElementWait(DepartLoc, 5).sendKeys("Testing Department");

		// Providing value to phone field
		By phoneLoc = By.xpath("//input[@name='Phone' and @type='text']");
		WebElement phoneEle = doElementWait(phoneLoc, 5);
		doElementHighlight(phoneEle);
		doElementWait(phoneLoc, 5).sendKeys("9876543234");

		// Providing values to Home field
		By homeLoc = By.xpath("//input[@name='HomePhone' and @type='text']");
		WebElement homeEle = doElementWait(homeLoc, 5);
		doElementHighlight(homeEle);
		doElementWait(homeLoc, 5).sendKeys("9876543234");

		// Providing values to mobile phone field
		By mobilephoneLoc = By.xpath("//input[@name='MobilePhone' and @type='text']");
		WebElement mobilephoneEle = doElementWait(mobilephoneLoc, 5);
		doElementHighlight(mobilephoneEle);
		doElementWait(mobilephoneLoc, 5).sendKeys("9876543234");

		// providing value to email field
		String emailfi = "testautomationcontact12" + "@test.com";
		By emailLoc = By.xpath("//input[@name='Email' and @type='text']");
		WebElement emailEle = doElementWait(emailLoc, 5);
		doElementHighlight(emailEle);
		doElementWait(emailLoc, 5).sendKeys(emailfi);

		// Providing value to Birthday field
		Date Birdate = new Date();
		SimpleDateFormat Birsdf = new SimpleDateFormat("MM/dd/yyyy");
		String BirformattedDate = Birsdf.format(Birdate);
		By birthLoc = By.xpath("//input[@name='Birthdate' and @type='text']");
		WebElement birthEle = doElementWait(birthLoc, 5);
		doElementHighlight(birthEle);
		doElementWait(birthLoc, 5).sendKeys(BirformattedDate);

		// Providing value to Mailstreet field
		By mailingstreetLoc = By.xpath("(//div[contains(@class,'slds-grow textarea-container')]/textarea)[1]");
		WebElement mailingstreetEle = doElementWait(mailingstreetLoc, 5);
		doElementHighlight(mailingstreetEle);
		doElementWait(mailingstreetLoc, 5).sendKeys("225 W WILSON AVE");

		// Entering Values to Mailing City field
		By mallingcityLoc = By.xpath("//input[@class='slds-input' and @name='Mailing_City_c__c']");
		WebElement maillingcityEle = doElementWait(mallingcityLoc, 5);
		doElementHighlight(maillingcityEle);
		doElementWait(mallingcityLoc, 5).sendKeys("Glendale");

		// Entering Values to Mailing State field
		By millingstateLoc = By.xpath("//input[@class='slds-input' and @name='Mailing_State_c__c']");
		WebElement millingstateEle = doElementWait(millingstateLoc, 5);
		doElementHighlight(millingstateEle);
		doElementWait(millingstateLoc, 5).sendKeys("California");

		// Entering Values to Mailing Country field
		By millingcountryLoc = By.xpath("//input[@class='slds-input' and @name='Mailing_Country_c__c']");
		WebElement millingcountryEle = doElementWait(millingcountryLoc, 5);
		doElementHighlight(millingcountryEle);
		doElementWait(millingcountryLoc, 5).sendKeys("United States");

		// Entering Values to milling pincode field
		By millingpinLoc = By.xpath("//input[@class='slds-input' and @name='Mailing_PostalCode_c__c']");
		WebElement millingpinEle = doElementWait(millingpinLoc, 5);
		doElementHighlight(millingpinEle);
		doElementWait(millingpinLoc, 5).sendKeys("91203");

		// Providing values to Language field
		By LangLoc = By.xpath("//input[@name='Languages__c' and @type='text']");
		WebElement LangEle = doElementWait(LangLoc, 5);
		doElementHighlight(LangEle);
		doElementWait(LangLoc, 5).sendKeys("English");

		// Providing value to description field
		By descLoc = By.xpath("(//div[contains(@class,'slds-grow textarea-container')]/textarea)[2]");
		WebElement descEle = doElementWait(descLoc, 5);
		doElementHighlight(descEle);
		doElementWait(descLoc, 5).sendKeys("This Contact is created as part of Selenium automation");

		// Clicking Save button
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
		js.executeScript("arguments[0].setAttribute('style', 'background: yellow; border: 2px solid red;');", locator);

	}

}

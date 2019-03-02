Welcome to the Hannon.TwoFactorAuth wiki!

**Basic Usage**



//Create Test account with Twilio
//Create email address to send from
//Add configurations to AppSettings tag in Web.Config
<appSettings>
    <add key="webpages:Version" value="3.0.0.0" />
    <add key="webpages:Enabled" value="false" />
    <add key="ClientValidationEnabled" value="true" />
    <add key="UnobtrusiveJavaScriptEnabled" value="true" />
    <add key="TwoFactorAuthTimeSpan" value="30" />
    <add key="TwoFactorAuthCookie" value="TwoFactorAuthCookie" />
    <add key="TwoFactorEnabled" value="false" />
    <add key="TwoFactorAuthFromEmail" value="patrick_hannon@hotmail.com" />
    <add key="TwoFactorAuthSmtpHost" value="smtp.live.com" />
    <add key="EmailPassword" value="123456" />
    <add key="TwoFactorAuthFromPhone" value="16822044385" />
    <add key="TwilioAuthToken" value="3234678b045b0e34e846b488057124da" />
    <add key="TwilioAccountSID" value="AC1d6399804fc513b01d62103ed1bde343" />
</appSettings>

//Declare configuration variables
private int _twoFactorAuthTimeSpan;
private string _twoFactorAuthCookie;
private string _twoFactorAuthSmtpHost;
private string _twoFactorAuthFromEmail;
private string _twoFactorAuthFromPhone;
private string _authToken;
private string _accountSID;
private string _emailPassword;
private readonly int _twoFactorTimeOut;
private bool _twoFactorEnabled;

//Initialize configuration variables
public TestController() 
{
	int.TryParse(ConfigurationManager.AppSettings["TwoFactorAuthTimeSpan"], out _twoFactorAuthTimeSpan);
	int.TryParse(ConfigurationManager.AppSettings["TwoFactorTimeOut"], out _twoFactorTimeOut);
	bool.TryParse(ConfigurationManager.AppSettings["TwoFactorEnabled"], out _twoFactorEnabled);
	_twoFactorAuthCookie = ConfigurationManager.AppSettings["TwoFactorAuthCookie"];
	_twoFactorAuthSmtpHost = ConfigurationManager.AppSettings["TwoFactorAuthSmtpHost"];
	_twoFactorAuthFromEmail = ConfigurationManager.AppSettings["TwoFactorAuthFromEmail"];
	_twoFactorAuthFromPhone = ConfigurationManager.AppSettings["TwoFactorAuthFromPhone"];
	_emailPassword = ConfigurationManager.AppSettings["EmailPassword"];
	_authToken = ConfigurationManager.AppSettings["TwilioAuthToken"];
	_accountSID = ConfigurationManager.AppSettings["TwilioAccountSID"];
	_connectionString = ConfigurationManager.ConnectionStrings["DefaultConnection"].ConnectionString;

	_rolesRepository = new RolesRepository(_connectionString);
	var smsConfigs = new InitTwoFactor()
	{
		TwoFactorAuthTimeSpan = _twoFactorAuthTimeSpan,
		TwoFactorAuthCookie = _twoFactorAuthCookie,
		TwoFactorAuthSmtpHost = _twoFactorAuthSmtpHost,
		TwoFactorAuthFromEmail = _twoFactorAuthFromEmail,
		TwoFactorAuthFromPhone = _twoFactorAuthFromPhone,
		AuthToken = _authToken,
		AccountSID = _accountSID,
		TwoFactorEnabled = _twoFactorEnabled,
		EmailPassword = _emailPassword
	};
	_twoFactorAuth = new TwoFactorAuth(smsConfigs);  
}

//Initialize providers email and cell
public ActionResult TwoFactor()
{
	TwoFactorViewModel model = new TwoFactorViewModel();
	if (user != null)
	{
		model.CellPhone = "8171231234";
		model.Email = "test@test.com";
	}
	return View(model);
}

//Validate the provider requested
[HttpPost]
public ActionResult TwoFactor(TwoFactorViewModel model)
{
	//what user value are we using: email or sms
	if (ModelState.IsValid)
	{
		var provider = model.Provider.Equals("Email") ? Provider.Email : Provider.SMS;
		var user = Session["User"] as User;
		var request = new TwoFactorRequestModel()
		{
			Provider = provider,
			UserValue = provider == Provider.Email ? user.Email : user.CellPhone
		};
		var response = _twoFactorAuth.CreateTwoFactorAuth(request, Session);
		//if code is good update UtcDate and Verified
	}
	//Save is validated to database, and utc saved time to associated tables..
	return RedirectToAction("VerifyCode", "Account");
}

//At this point either an SMS message OR Email has been recieved with 6 digit code
public ActionResult VerifyCode()
{
	var model = new VerifyCodeViewModel();
	//Save is validated to database, and utc saved time to associated tables..
	return View(model);
}

//This Verifies the code, sets the required cookie and give the life span
[HttpPost]
public async Task<ActionResult> VerifyCode(VerifyCodeViewModel model)
{
	var request = new TwoFactorRequestModel()
	{
		Code = model.Code
	};
	if (ModelState.IsValid)
	{
		var response = _twoFactorAuth.VerifyCode(model.Code, Session, Response);
		//Save is validated to database, and utc saved time to associated tables..
		model.Status = response.Status;
		model.Message = response.Message;
		var user = await Task.Run(() => UserManager.FindByNameAsync(User.Identity.GetUserName()));

		user.Verified = true;
		user.UtcDateExpire = DateTime.UtcNow.AddDays(_twoFactorAuthTimeSpan);
		await UserManager.UpdateAsync(user);
		return RedirectToAction("Index", "Home");
	}
	return View(model);
}
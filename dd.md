GOOS 上課 steps & code snippet

位置在：http://bit.ly/91-GOOS

201707 GOOS Workshop Tips

前置

先 build solution 自動下載 nuget package 的參考元件

----------
從無到有
新增一個 failed accetpance testing 紅燈，完成對需求的描述

在測試專案中，新增一個 features 與 steps 與 PageObjects 資料夾
在 features 資料夾中，新增一個 BudgetCreate.feature，並產生 steps definition

    Feature: BudgetCreate
     
    Scenario: Add a budget successfully
            Given go to adding budget page
            When I add a buget 2000 for "2017-10"
            Then it should display "added successfully"
  - 按下右鍵產生 steps definitions: steps/BudgetCreateSteps.cs

修改 BudgetCreateSteps.cs，完成 steps 內容，並產生 page object

  - 加上 `[Scope(Feature = "BudgetCreate")]`
  - 使 Steps 繼承自 Fluent
    `public class BudgetCreateSteps : FluentTest`
  - 新增 Page Object `BudgetCreatePage`  至 field
    - `private BudgetCreatePage _budgetCreatePage;`
    - 產生 BudgetCreatePage 至 PageObjects 目錄底下
  - 加上 `[BeforeScenario]` event hook , 指定 web testing 瀏覽器
    [BeforeScenario()]
    public void BeforeScenario()
    {
        SeleniumWebDriver.Bootstrap(SeleniumWebDriver.Browser.Chrome);
    }
  - 在 constructor 中，初始化 page object: BudgetCreatePage, 並將 FluentTest 傳入當參數
    public BudgetCreateSteps()
    {
        this._budgetCreatePage= new BudgetCreatePage(this);
    }
  - 完成 BudgetCreatePage 的建構式與 page object 繼承
    - 繼承自 `PageObject<BudgetCreatePage>`
    internal class BudgetCreatePage : PageObject<BudgetCreatePage>
    {
        public BudgetCreatePage(FluentTest test) : base(test)
        {
        }
    }
  - 完成 `[Give("go to adding the budget page")]`
    [Given(@"go to adding budget page")]
    public void GivenGoToAddingBudgetPage()
    {
        this._budgetCreatePage.Go();
    }
  - 完成 `[When(@"I add a buget (.*) for ""(.*)""")]`
    [When(@"I add a buget (.*) for ""(.*)""")]
    public void WhenIAddABugetFor(int amount, string yearMonth)
    {
        this._budgetCreatePage
            .Amount(amount)
            .Month(yearMonth)
            .AddBudget();
    }
    - 產生 `.Amount()`，返回 BudgetCreatePage
    - 產生 `.Month(yearMonth)`，返回 BudgetCreatePage
    - 產生 `.AddBudget()`，返回 BudgetCreatePage
  - 完成 `[Then(@"it should display ""(.*)""")]`
    [Then(@"it should display ""(.*)""")]
    public void ThenItShouldDisplay(string message)
    {
        this._budgetCreatePage.ShouldDisplay(message);
    }
    - 產生 `ShouldDisplay()`
    internal class BudgetCreatePage : PageObject<BudgetCreatePage>
    {
        public BudgetCreatePage(FluentTest test) : base(test)
        {
        }
     
        public BudgetCreatePage Amount(int amount)
        {
            throw new System.NotImplementedException();
        }
     
        public BudgetCreatePage Month(string yearMonth)
        {
            throw new System.NotImplementedException();
        }
     
        public BudgetCreatePage AddBudget()
        {
            throw new System.NotImplementedException();
        }
     
        public BudgetCreatePage ShouldDisplay(string message)
        {
            throw new System.NotImplementedException();
        }
    }


> Page Object 設計時，返回自己，稱為 Fluent Interface, 可以有效讓 scenario 在操作 page object 時更語意化


----------
完成 Page Object 的內容

定義 BudgetCreatePage 的 Url 

  - `this.Url = $"{PageContext.Domain}/budget/add";`
  - 將 Context 抽到 PageContext 靜態類別中
    
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497340408582_image.png

  - 產生並完成 PageContext.Domain property
        internal class PageContext
        {
            public static string Domain
            {
                get { return "http://localhost:58527"; }
            }
        }

完成 `Amount()` 與 `Month()` 內容，都是在 page 上填值的動作，使用 `Enter()`與`In()`即可
完成 `AddBudget()`, 按下 submit 按鈕。

  - `I.Click("input[type=\"submit\"]");`

完成 `ShouldDisplay()`，使用 `Assert().Text().In()`

        internal class BudgetCreatePage : PageObject<BudgetCreatePage>
        {
            public BudgetCreatePage(FluentTest test) : base(test)
            {
                this.Url = $"{PageContext.Domain}/budget/add";
            }
    
            public BudgetCreatePage Amount(int amount)
            {
                I.Enter(amount.ToString()).In("#amount");
                return this;
            }
    
            public BudgetCreatePage Month(string yearMonth)
            {
                I.Enter(yearMonth).In("#month");
                return this;
            }
    
            public void AddBudget()
            {
                I.Click("input[type=\"submit\"]");
            }
    
            public void ShouldDisplay(string message)
            {
                I.Assert.Text(message).In("#message");
            }
        }

已完成第一個驗收測試，手動測試，如預期般得到 404 error，test failed

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497340631549_image.png

----------
用最簡單的方式，通過紅燈，得到綠燈

新增一個 BudgetController

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497342783968_image.png

  - 完成 Controller 內容，hard-code return 成功的訊息內容
        public class BudgetController : Controller
        {
            // GET: Budget
            public ActionResult Add()
            {
                return View();
            }
            [HttpPost]
            public ActionResult Add(BudgetAddViewModel model)
            {
                ViewBag.Message = "added successfully";
                return View(model);
            }
        }

產生 `BudgetAddViewModel`

    
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497343107485_image.png

        public class BudgetAddViewModel
        {
            public int Amount { get; set; }
            public string Month { get; set; }
        }


  - 產生 `View`
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497343199260_image.png


完成 View, Add.cshtml

    @model GOOS_Sample.Models.ViewModels.BudgetAddViewModel
    @{
        ViewBag.Title = "Add";
        Layout = "~/Views/Shared/_Layout.cshtml";
    }
    <h2>Add</h2>
    @using (Html.BeginForm())
    {
        @Html.AntiForgeryToken()
        <div class="form-horizontal">
            <h4>BudgetAddViewModel</h4>
            <hr />
            @Html.ValidationSummary(true, "", new { @class = "text-danger" })
            <div class="form-group">
                @Html.LabelFor(model => model.Amount, htmlAttributes: new { @class = "control-label col-md-2" })
                <div class="col-md-10">
                    @Html.EditorFor(model => model.Amount, new { htmlAttributes = new { @class = "form-control", id = "amount" } })
                    @Html.ValidationMessageFor(model => model.Amount, "", new { @class = "text-danger" })
                </div>
            </div>
            <div class="form-group">
                @Html.LabelFor(model => model.Month, htmlAttributes: new { @class = "control-label col-md-2" })
                <div class="col-md-10">
                    @Html.EditorFor(model => model.Month, new { htmlAttributes = new { @class = "form-control", id = "month" } })
                    @Html.ValidationMessageFor(model => model.Month, "", new { @class = "text-danger" })
                </div>
            </div>
            <div class="form-group">
                <div class="col-md-offset-2 col-md-10">
                    <input type="submit" value="Create" class="btn btn-default" />
                    
                    @if (ViewBag.Message != null)
                    {
                        <span id="message" style="color: blue">@ViewBag.Message </span>
                    }
                </div>
            </div>
        </div>
    }
    @section Scripts {
        @Scripts.Render("~/bundles/jqueryval")
    }


- 網頁已經可以訪問
  
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497343367651_image.png


執行自動測試，得到綠燈

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497343439882_image.png


執行手動測試，也如預期

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497343514165_image.png

----------
重構，先針對測試程式
將 [BeforeScenario] 中 browser setting 抽到 Hook.cs 中
- Steps 資料夾中，新增一個 Common 資料夾
  - 新增一個 Specflow Hooks
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497343909606_image.png

  - 完成 Hooks.cs 內容，設定 browser setting 不需要每個 scenario 都重設，先設定在有標記 tag 為 `@web` 的 feature 
    [Binding]
    public sealed class Hooks
    {
        [BeforeFeature()]
        [Scope(Tag = "web")]
        public static void SetBrowser()
        {
            SeleniumWebDriver.Bootstrap(SeleniumWebDriver.Browser.Chrome);
        }
    }
  - 移除 `BudgetCreateSteps` 裡面 `[BeforeScenario]`的 browser setting
  - 在 BudgetCreate.feature 上，標記 `@web` 的 tag
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497344218140_image.png

重構測試程式完畢，重新執行自動測試，應仍得到綠燈
新增一個 failed 的 BudgetController integration test case (with cucumber)

新增一個 BudgetController 的 feature 檔

    Feature: BudgetController
    
    Scenario: Add a budget record
            When add a budget
            | Amount | Month   |
            | 2000   | 2017-02 |
            Then ViewBag should have a message for adding successfully
            And it should exist a budget record in budget table
            | Amount | YearMonth |
            | 2000   | 2017-02   |


> 注意：這個整合測試案例應考量 repeatable, 如果資料重複新增，就會 error。我們等等使用  tag 來做資料清除的動作

產生 BudgetControllerSteps.cs

- 初始化測試目標
    private BudgetController _budgetController;
     
    [BeforeScenario()]
    public void BeforeScenario()
    {
        this._budgetController = new BudgetController();
    }
- 完成 `[When(@"add a budget")]` 
    [When(@"add a budget")]
    public void WhenAddABudget(Table table)
    {
        var model = table.CreateInstance<BudgetAddViewModel>();
        var result = this._budgetController.Add(model);
     
        ScenarioContext.Current.Set<ActionResult>(result);
    }
- 完成 `[Then(@"ViewBag should have a message for adding successfully")]`內容
    [Then(@"ViewBag should have a message for adding successfully")]
    public void ThenViewBagShouldHaveAMessageForAddingSuccessfully()
    {
        var result = ScenarioContext.Current.Get<ActionResult>() as ViewResult;
        string message = result.ViewBag.Message;
        message.Should().Be(GetAddingSuccessfullyMessage());
    }
     
    private static string GetAddingSuccessfullyMessage()
    {
        return "added successfully";
    }
> 要完成`[Then(@"it should exist a budget record in budget table")]`需先透過 ORM 去 DB 撈資料，確定 DB 有一筆資料存在

在資料庫中建立 table: Budget

- SQL statement 如下，我們將 `YearMonth`設定為 PKey, 避免重複
    CREATE TABLE [dbo].[Budgets] (
        [Amount]    DECIMAL (18) NOT NULL,
        [YearMonth] VARCHAR (7)  NOT NULL,
        CONSTRAINT [PK_Budgets] PRIMARY KEY CLUSTERED ([YearMonth] ASC)
    );

建立 EF data model

- 新增一個 DataModelsForIntegrationTest 資料夾
- 新增一個 `BudgetModel` 的 Entity Data Model
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497345292156_image.png

- 設定 connection string
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497345385508_image.png

- 給 connection string 與 dbcontext 一個名字
  
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497345445864_image.png

- 選擇 `Budgets` table，決定命名慣例，給命名空間
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497345729306_image.png

- 完成 `[Then(@"it should exist a budget record in budget table")]` 內容


            [Then(@"it should exist a budget record in budget table")]
            public void ThenItShouldExistABudgetRecordInBudgetTable(Table table)
            {
                using (var dbcontext = new NorthwindEntitiesForTest())
                {
                    var budget = dbcontext.Budgets
                        .FirstOrDefault();
                    budget.Should().NotBeNull();
                    table.CompareToInstance(budget);
                }
            }

執行測試，得到一個紅燈，failed 原因是預期 DB 應該要存在一筆資料，但找不到資料

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497346051443_image.png

----------
調整 BudgetController.Add() 以通過紅燈，得到綠燈
在 Production  MVC 中，Models 裡加入一個 DataModels 的資料夾
新增一個 Production 要用的 EF data model
- 連到同一座 DB
  
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497346431770_image.png

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497346453226_image.png

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497346469235_image.png


修正 BudgetController.Add() 內容
- 透過 EF 去新增一筆 budget 資料到 DB 中
            [HttpPost]
            public ActionResult Add(BudgetAddViewModel model)
            {
                using (var dbcontext= new NorthwindEntities())
                {
                    var budget = new Budget() {Amount = model.Amount, YearMonth = model.Month};
                    dbcontext.Budgets.Add(budget);
                    dbcontext.SaveChanges();
                }
                ViewBag.Message = "added successfully";
                return View(model);
            }

執行整合測試程式，會發現 failed, 原因是找不到 connection string 區塊
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497346649098_image.png

- 找到 test project 的 App.Config, 加入在 production 的 Web.Config 裡 connection string 的內容
      <connectionStrings>
        <add name="NorthwindEntitiesForTest" connectionString="metadata=res://*/DataModelsForIntegrationTest.BudgetModel.csdl|res://*/DataModelsForIntegrationTest.BudgetModel.ssdl|res://*/DataModelsForIntegrationTest.BudgetModel.msl;provider=System.Data.SqlClient;provider connection string=&quot;data source=(localdb)\v11.0;initial catalog=Northwind;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework&quot;" providerName="System.Data.EntityClient" />
        <add name="NorthwindEntities" connectionString="metadata=res://*/Models.DataModels.BudgetModel.csdl|res://*/Models.DataModels.BudgetModel.ssdl|res://*/Models.DataModels.BudgetModel.msl;provider=System.Data.SqlClient;provider connection string=&quot;data source=(localdb)\v11.0;initial catalog=Northwind;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework&quot;" providerName="System.Data.EntityClient" />
      </connectionStrings>

- 接著執行測試，會得到綠燈

> 但執行第二次測試時，就會得到一個 PKey 重複的 exception，因為重複新增同樣 YearMonth 的資料

透過 EF 在每一次測試執行前，清除 table 的測試資料

- 在 BudgetControllerSteps 的 `[BeforeScenario]` 清除資料
    [BeforeScenario()]
    public void BeforeScenario()
    {
        this._budgetController = new BudgetController();
     
        using (var dbcontext = new NorthwindEntitiesForTest())
        {
            dbcontext.Database.ExecuteSqlCommand("TRUNCATE TABLE [Budgets]");
        }
    }

重複執行整合測試，通過測試，但UI的驗收測試重複執行仍會失敗，因為那個測試並沒有清理測試資料。


重構測試程式，將清理 table 測試資料，改標記 tag 即可清理

在 Hooks 裡加入，針對 CleanTable tag 即可清理某 table 測試資料

- 每一次 BeforeScenario 都會檢查 scenario 是否包含 Clean開頭的 tag, 並擷取 Clean之後的 table name 進行 truncate
            [BeforeScenario()]
            public void CleanTable()
            {
                var tags = ScenarioContext.Current.ScenarioInfo.Tags
                    .Where(x => x.StartsWith("Clean"))
                    .Select(x => x.Replace("Clean", ""));
                if (!tags.Any())
                {
                    return;
                }　
                using (var dbcontext = new NorthwindEntities())
                {
                    foreach (var tag in tags)
                    {
                        dbcontext.Database.ExecuteSqlCommand($"TRUNCATE TABLE [{tag}]");
                    }
                    dbcontext.SaveChangesAsync();
                }
            }


- 針對 BudgetController.feature 的 scenario 加入 @CleanBudgets tag
    Feature: BudgetController
    @CleanBudgets
    Scenario: Add a budget record
            When add a budget
            | Amount | Month   |
            | 2000   | 2017-02 |
            Then ViewBag should have a message for adding successfully
            And it should exist a budget record in budget table
            | Amount | YearMonth |
            | 2000   | 2017-02   |
- 移除 BudgetControllerSteps.cs 中清理資料的處理
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497429222449_image.png

- 在驗收測試上，也加入 @CleanBudgets 的 tag
    @web
    Feature: BudgetCreate
    
    @CleanBudgets
    Scenario: Add a budget successfully
            Given go to adding budget page
            When I add a buget 2000 for "2017-10"
            Then it should display "added successfully"

執行所有測試，確保 repeatable 沒問題

確保在 `[BeforeScenario]` 與 `[AfterFeature]` 都要清理資料，重構測試程式中的 Hooks.cs

            [BeforeScenario()]
            public void BeforeScenarioCleanTable()
            {
                CleanTableByTags();
            }
    
            [AfterFeature()]
            public static void AfterFeatureCleanTable()
            {
                CleanTableByTags();
            }
    
            private static void CleanTableByTags()
            {
                var tags = ScenarioContext.Current.ScenarioInfo.Tags
                    .Where(x => x.StartsWith("Clean"))
                    .Select(x => x.Replace("Clean", ""));
    
                if (!tags.Any())
                {
                    return;
                }
    
                using (var dbcontext = new NorthwindEntities())
                {
                    foreach (var tag in tags)
                    {
                        dbcontext.Database.ExecuteSqlCommand($"TRUNCATE TABLE [{tag}]");
                    }
    
                    dbcontext.SaveChangesAsync();
                }
            }



新增一個失敗的 BudgetController.Add() 的獨立單元測試

`BudgetController.Add()` 應相依於 `BudgetService.Create()`

- 在測試專案中的 Controllers 資料夾，新增一個單元測試為 BudgetControllerTests.cs，設計 `IBudgetService`, 使用 NSub 產生 fake object 並從 BudgetController 的 constructor 做依賴注入，期待 `IBudgetService` 應被呼叫 `Create()` 方法一次
  
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497429961403_image.png

- 使用 Nuget 參考 NSubstitute package
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497430109472_image.png

- 完成 isolated unit test of BudgetControllerTests
        [TestClass()]
        public class BudgetControllerTests
        {
            private BudgetController _budgetController;
            private IBudgetService budgetServiceStub = Substitute.For<IBudgetService>();
            [TestMethod()]
            public void AddTest_add_budget_successfully_should_invoke_budgetService_Create_one_time()
            {
                this._budgetController = new BudgetController(budgetServiceStub);            
                var model = new BudgetAddViewModel()
                    {Amount = 2000, Month = "2017-02"};
                var result = this._budgetController.Add(model);
                budgetServiceStub.Received()
                    .Create(Arg.Is<BudgetAddViewModel>(x => x.Amount == 2000 && x.Month == "2017-02"));
            }
        }
  - 產生 `IBudgetService` to production code Models\IBudgetService.cs
    
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497430257574_image.png



  - 產生 `BudgetController(IBudgetService service)` 的 constructor
    private IBudgetService budgetServiceStub;
     
    public BudgetController(IBudgetService budgetServiceStub)
    {
        this.budgetServiceStub = budgetServiceStub;
    }
  - 產生 `IBudgetService.Create()` 方法
    public interface IBudgetService
    {
        void Create(BudgetAddViewModel budget);
    }


> 已完成 isolated unit test，但編譯過不了，因為動到了 BudgetController 的 constructor, integration  test compile error


    [BeforeScenario()]
    public void BeforeScenario()
    {
        this._budgetController = new BudgetController();
    }
- 先產生 BudgetController 無參數建構式
    private IBudgetService budgetServiceStub;
     
    public BudgetController()
    {
    }
     
    public BudgetController(IBudgetService budgetServiceStub)
    {
        this.budgetServiceStub = budgetServiceStub;
    }

執行所有測試，得到一個 failed unit test of BudgetControllerTests

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497430778581_image.png



----------
通過 BudgetController.Add() 的 failed isolated unit test

調整 BudgetController.Add()，透過 IBudgetService.Create()  來完成

            [HttpPost]
            public ActionResult Add(BudgetAddViewModel model)
            {
                this.budgetServiceStub.Create(model);
                ViewBag.Message = "added successfully";
                return View(model);
            }
- 單元測試通過，但整合測試與驗收測試同時失敗，原因是 this.budgetService 為 null，我們需要讓 ASP.NET MVC controller 注入需要的 IBudgetService instance，或是無參數建構式執行預設行為
增加一個實際的 BudgetService: IBudgetService，以通過整合測試與驗收測試
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497431141645_image.png

- 產生 `BudgetService` class
    public class BudgetService : IBudgetService
    {
        public void Create(BudgetAddViewModel budget)
        {
            throw new System.NotImplementedException();
        }
    }
- 將原本 controller 裡面實際新增資料的程式碼，放到 `BudgetService.Create()` 中
    public class BudgetService : IBudgetService
    {
        public void Create(BudgetAddViewModel model)
        {
            using (var dbcontext = new NorthwindEntities())
            {
                var budget = new Budget() { Amount = model.Amount, YearMonth = model.Month };
                dbcontext.Budgets.Add(budget);
     
                dbcontext.SaveChanges();
            }
        }
    }

執行所有測試，全部都得到綠燈


> 前兩個步驟順序可能也可以調整，例如先產生 BudgetService, 而不是 IBudgetService, 這樣可以透過 ReSharper 將 BudgetController.Add() 裡面的程式碼，Extract class to BudgetService
----------
重構 BudgetController 裡面的變數命名
    private IBudgetService budgetService;
     
    public BudgetController()
    {
        this.budgetService = new BudgetService();
    }
     
    public BudgetController(IBudgetService budgetService)
    {
        this.budgetService = budgetService;
    }


- production code 中不應該出現 stub 的名稱
調整 Production code 作法，引入 DI framework 來協助 Controller 依賴注入
- 透過 Nuget 參考 `Unity.Mvc5`
  
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497431751900_image.png

- 在 `Application_Start()` 裡面加入 `UnityConfig.RegisterComponents();`
            protected void Application_Start()
            {
                AreaRegistration.RegisterAllAreas();
                UnityConfig.RegisterComponents();
                FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
                RouteConfig.RegisterRoutes(RouteTable.Routes);
                BundleConfig.RegisterBundles(BundleTable.Bundles);
            }


- 在 `UnityConfig.RegisterComponents()` 裡面加入註冊`container.RegisterType<IBudgetService, BudgetService>();`
    public static class UnityConfig
    {
        public static void RegisterComponents()
        {
            var container = new UnityContainer();
     
            // register all your components with the container here
            // it is NOT necessary to register your controllers
     
            // e.g. container.RegisterType<ITestService, TestService>();
            container.RegisterType<IBudgetService, BudgetService>();
            DependencyResolver.SetResolver(new UnityDependencyResolver(container));
        }
    }


- 移除 BudgetController 裡的無參數建構式，交給 Unity 做依賴注入的動作
  
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497432023958_image.png

- 在 `BudgetControllerSteps` 裡面，先 hard-code 使用 `new BudgetService()` 來模擬整合測試
    [BeforeScenario()]
    public void BeforeScenario()
    {
        this._budgetController = new BudgetController(new BudgetService());
    }

執行所有測試，確保 Unity.Mvc5 有正常運作

----------
重構，測試專案裡也採用 Unity 來進行依賴注入，讓整合測試擬真

在測試專案，透過 Nuget 參考 Unity

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497432443424_image.png


在 Hooks.cs 裡面，加入註冊 container 的程式碼

            [BeforeTestRun()]
            public static void RegisterDIContainer()
            {
                UnityContainer = new UnityContainer();
                UnityContainer.RegisterType<IBudgetService, BudgetService>();
            }
            public static IUnityContainer UnityContainer
            {
                get;
                set;
            }

調整 BudgetControllerSteps 裡面，改從 DI container 拿到 BudgetController

    [BeforeScenario()]
    public void BeforeScenario()
    {
        //this._budgetController = new BudgetController(new BudgetService());
        this._budgetController = Hooks.UnityContainer.Resolve<BudgetController>();
    }

執行所有測試，通過所有測試


----------
新增一個 failed 的 BudgetService.Create() 的 isolated unit test

在測試專案建立一個 Models 資料夾，底下新增一個 BudgetServiceTests unit test

- BudgetService 存取 budget 資料的部分，應透過 `IRepository<Budget>` 進行，期望呼叫 `BudgetService.Create()`的時候，應呼叫 `IRepository<Budget>.Save()` 一次
            private BudgetService _budgetService;
            private IRepository<Budget> _budgetRepositoryStub = Substitute.For<IRepository<Budget>>();
            [TestMethod()]
            public void CreateTest_should_invoke_repository_one_time()
            {
                this._budgetService = new BudgetService(_budgetRepositoryStub);
                var model = new BudgetAddViewModel { Amount = 2000, Month = "2017-02" };
                this._budgetService.Create(model);
                _budgetRepositoryStub.Received()
                    .Save(Arg.Is<Budget>(x => x.Amount == 2000 && x.YearMonth == "2017-02"));
            }
- 產生 `IRepository<T>` interface
  
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497453460697_image.png

- 產生 `BudgetService` 的 constructor
    private IRepository<Budget> _budgetRepository;
     
    public BudgetService(IRepository<Budget> budgetRepository)
    {
        _budgetRepository = budgetRepository;
    }
- 產生 `IRepository<T>` 的 `Save()` 
    public interface IRepository<T>
    {
        void Save(T entity);
    }

執行該單元測試，得到一個 failed 的紅燈

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497453743485_image.png

----------
調整 BudgetService.Create() 內容，以通過 failed isolated unit test

改透過 IRepository<Budget>.Save() 來新增一筆 budget

    public void Create(BudgetAddViewModel model)
    {
        var budget = new Budget() { Amount = model.Amount, YearMonth = model.Month };
        this._budgetRepository.Save(budget);
     
        //using (var dbcontext = new NorthwindEntities())
        //{
        //    var budget = new Budget() { Amount = model.Amount, YearMonth = model.Month };
        //    dbcontext.Budgets.Add(budget);
     
        //    dbcontext.SaveChanges();
        //}
    }

通過 BudgetService.Create() 的單元測試

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497454008372_image.png



> 但原本的整合測試跟驗收測試都失敗了，因為我們還沒實際把資料寫入資料庫


----------
新增一個 BudgetRepository: IRepository<Budget> 來通過驗收測試與整合測試

先到 UnityConfig.RegisterComponents() 註冊 IRepository<Budget> 要使用 BudgetRepository

            public static void RegisterComponents()
            {
                var container = new UnityContainer();
    
                container.RegisterType<IRepository<Budget>, BudgetRepository>();
                container.RegisterType<IBudgetService, BudgetService>();
    
                DependencyResolver.SetResolver(new UnityDependencyResolver(container));
            }


- 產生 BudgetRepository
  
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497454276347_image.png

- 實作 `IRepository<Budget>`
    public class BudgetRepository : IRepository<Budget>
    {
        public void Save(Budget entity)
        {
            throw new System.NotImplementedException();
        }
    }
- 將原本 `BudgetService.Create()` 裡面新增資料的部分，搬到 `BudgetRepository.Save()` 裡面
    public class BudgetRepository : IRepository<Budget>
    {
        public void Save(Budget budget)
        {
            using (var dbcontext = new NorthwindEntities())
            {
                dbcontext.Budgets.Add(budget);
                dbcontext.SaveChanges();
            }
        }
    }

在測試專案中的 Hooks, 註冊 IRepository<Budget> 為 BudgetRepository 到 container 中

- Hooks
            [BeforeTestRun()]
            public static void RegisterDIContainer()
            {
                UnityContainer = new UnityContainer();
                UnityContainer.RegisterType<IRepository<Budget>, BudgetRepository>();
                UnityContainer.RegisterType<IBudgetService, BudgetService>();
            }

執行所有測試，全部都綠燈


需求異動
如果該年月 budget 資料已經存在，我希望是 update 的動作，而不是報錯
----------
新增一個 failed 驗收測試，當年月資料已經存在，畫面要呈現 update successfully
- 在 BudgetCreate.feature 裡面新增一個 scenario for update
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497455419097_image.png

    @CleanBudgets
    Scenario: Add a budget when there was existed a record of unique month
            Given go to adding budget page
            And Budget table existed budgets
            | Amount | YearMonth |
            | 999    | 2017-10   |
            When I add a buget 2000 for "2017-10"
            Then it should display "updated successfully"


- 產生 step definitions 到 clipboard
  
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497455492579_image.png

- 貼到 BudgetCreateSteps 裡面
    [Given(@"Budget table existed budgets")]
    public void GivenBudgetTableExistedBudgets(Table table)
    {
        ScenarioContext.Current.Pending();
    }


- 將 scenario 上的 table 透過 `CreateSet<T>` 與 EF，新增測試資料到資料庫裡
    [Given(@"Budget table existed budgets")]
    public void GivenBudgetTableExistedBudgets(Table table)
    {
        var budgets = table.CreateSet<Budget>();
        using (var dbcontext = new NorthwindEntitiesForTest())
        {
            dbcontext.Budgets.AddRange(budgets);
            dbcontext.SaveChanges();
        }
    }

執行測試，得到一個 failed 的驗收測試紅燈，出錯原因是 pkey 重複，畫面出現 500 error

https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497455746771_image.png



----------
調整 Production Code 以通過驗收測試，問題是，怎麼調？
Brain Storming
- 要呈現什麼訊息是誰的職責？
- 什麼情況該呈現這個訊息，又是誰的職責？
----------
Tell, Don’t Ask
- 呈現什麼訊息內容，是 controller 決定的
- 何時該呈現 “added successfully” 與 “updated successfully” 是 BudgetService 的判斷決定的


> 如何把上述兩個東西揉在一起？
> 我選擇了 event

調整 BudgetController.Add() 內容

- 註冊 BudgetService 的 event
    [HttpPost]
    public ActionResult Add(BudgetAddViewModel model)
    {
        this.budgetService.Created += (sender, e) => { ViewBag.Message = "added successfully"; };
        this.budgetService.Updated += (sender, e) => { ViewBag.Message = "updated successfully"; };
     
        this.budgetService.Create(model);
        //ViewBag.Message = "added successfully";
     
        return View(model);
    }


- 產生 `Created` 與 `Updated` event
    public interface IBudgetService
    {
        void Create(BudgetAddViewModel budget);
        event EventHandler Created;
        event EventHandler Updated;
    }


- 實作 IBudgetService event
  
https://d2mxuefqeaa7sj.cloudfront.net/s_B51E092DF279223270DB1BF3BC0A2D4C4D1258D2B990139FF9FB8F8DD0A14FDD_1497456502378_image.png


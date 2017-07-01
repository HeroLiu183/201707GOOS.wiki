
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

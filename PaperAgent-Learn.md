### 08/4
<img width="450" height="600" alt="image" src="https://github.com/user-attachments/assets/8899c70a-aeae-41a7-83bc-d9bcce912a67" />
<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/5fc1a0fb-d0fe-44e5-ae23-11380af3df53" />

**Household** is your master list of customers — one row per delivery address. IsActive lets you soft-delete a household without losing history.

**Publication** holds your catalogue of papers and magazines. Frequency (Daily/Weekly/Monthly) and PricePerIssue drive the billing math. Type can distinguish newspapers from magazines.

**Subscription** is the join between a household and a publication. Quantity handles households that take 2 copies of the same paper. StartDate/EndDate lets you track when they first subscribed and if they permanently stopped.

**PauseRequest** stores vacation/absence periods per subscription. One subscription can have many pauses over time. The billing logic checks this table to subtract paused days.

**PublicationCalendar** is a per-publication calendar of actual issue dates. This is important because Manorama may not print on certain public holidays — so you don't bill for days there was no issue to deliver.

**DeliveryLog** is an optional daily log you can use to mark actual deliveries. Useful if you want to track missed deliveries that weren't due to a pause (e.g. the paper wasn't available that day).

**Bill** is one bill per household per month. IsPaid gives you a quick payment status flag.

**BillLineItem** breaks the bill down by subscription. It stores IssuesDelivered and IssuesPaused so the household can see exactly how the amount was calculated. PublicationName is stored as a string here so the bill stays readable even if a publication is later renamed.

**PaymentRecord** handles the real world — some households pay in parts, or pay in advance. This lets you record multiple payments against one bill with a PaymentMode (cash, UPI, etc.).

### 09/04
1. MauiProgram.cs acts like program.cs in .net. All services registered here. This is the entry point
2. MainPage.xaml + MainPage.xaml is together called the code behind. This is the UI and related logic
3. AppShell.xaml helps in navigation. Shell is MAUI's built-in navigation system. 

### 13/4 -
A partial class is used to split a class definition. Each partial class gets combined when the code is combiled. 

Given below is a structure I think we'll be following along these days.<br>
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/37446fc4-b29b-4c2a-b7d0-c24b277423ca" />

### 18/4 - 
Added the household and subscription models into the model folder

### 01/5 -
MauiProgram.cs ill db de oru singleton register cheythu. app.xaml.cs ill  databaseService constructor ayit kodkkumbo , DI vazhi nerthe create chytha singleton ingott pass avanam arunu. But sumhow, that led to this issue: 

<img width="1012" height="100" alt="image" src="https://github.com/user-attachments/assets/510664b7-a8a9-4ff3-a2e1-41d100d5a3ab" />
As we read in [reddit](https://www.reddit.com/r/dotnetMAUI/comments/17470kw/google_play_console_detects_java_bug_in_prelaunch/). 

So on wrapping InitAsync inside Task.Run() — this runs it on a background thread — and then .Wait() tells the constructor to pause and wait for it to finish before continuing. So the app doesn't proceed until the database is fully ready.

### 02/5

Added an ObservableCollection inside the HouseholdPageViewModel . A normal List<T> doesn't notify the UI when you add or remove items. ObservableCollection<T> does — it fires a notification automatically and the UI refreshes instantly. Here T means the type of data we store inside the observable list. Here we store households. 

ViewModel needs access to the database to load households. This means HouseholdsPageViewModel needs a DatabaseService injected into it.

### 04/5
<img width="960" height="354" alt="image" src="https://github.com/user-attachments/assets/1d1b6722-7282-49f8-a5aa-f694857e59d6" />

### 05/5
<img width="973" height="400" alt="image" src="https://github.com/user-attachments/assets/c3290f60-6730-4d32-8e8a-3d57561e184d" />

### 06/5 
Inside HouseholdsPage.xaml , <br>
<img width="817" height="106" alt="image" src="https://github.com/user-attachments/assets/05df7094-0ce1-4eba-804b-c252417da68f" />

### 08/5
This is prolly the realation between these files <br>
<img width="534" height="224" alt="image" src="https://github.com/user-attachments/assets/edef5519-a56f-4f00-b811-ca8061b5f28e" />

Following are some related flows - which teaches the concepts: <br>
<img width="431" height="251" alt="image" src="https://github.com/user-attachments/assets/c4e43e48-89a5-4aac-bbe6-d7b60379c4af" /><br>
<img width="407" height="227" alt="image" src="https://github.com/user-attachments/assets/fb2d7ae5-5476-4915-9afe-5ef31d2bd5b9" /><br>
<img width="417" height="295" alt="image" src="https://github.com/user-attachments/assets/70a5c7c0-1177-42b3-ad18-79291bfc252b" /><br>

### 12/05 -
Learnt some new stuff niger. What we did is creating a form control for name and address, getting it and storing it in db. But this threw an error. Need to see. todays learning reference: <br>
<img width="374" height="128" alt="image" src="https://github.com/user-attachments/assets/d5fe7c8c-39ed-4ea4-931d-18c115dc5d99" /><br>

<img width="381" height="269" alt="image" src="https://github.com/user-attachments/assets/25096ec0-c00d-438f-828b-83e66f28642e" /><br>

<img width="368" height="238" alt="image" src="https://github.com/user-attachments/assets/e3e8bf56-c080-4956-8fe3-93389676d4ce" /><br>

<img width="359" height="178" alt="image" src="https://github.com/user-attachments/assets/4056e678-d1ec-4236-b4ed-6532de13bdcf" /><br>

### 13/05 -
Was trying to add a new household. But on clicking the Add Household button. The error FORTIFY: pthread_mutex_lock called on a destroyed mutex I got. It is a threading issue. It means something is trying to update the UI from a background thread.<br>
<img width="548" height="195" alt="image" src="https://github.com/user-attachments/assets/27b4f05a-6f58-43db-8137-053a03ff32e8" /><br>
<img width="558" height="276" alt="image" src="https://github.com/user-attachments/assets/b12b9c87-e47a-486d-8012-b0e7ce3dc010" /><br>
async/await moves us to a background thread. MainThread.BeginInvokeOnMainThread brings us back to main. 

That didnt resolve. So added some exception handlers (for the case of _db being null and all). That also didn't help. Upon debugging, we saw NOT NULL constraint failed: Household.Phone
Phone was an optional field — a household doesn't need to have it. So it shouldn't be [NotNull]. But as the db schema was already written, we had to uninstall the app (all db and data deleted) and then make the chng in code and then re-run the app. Got the o/p<br>
<img width="235" height="347" alt="image" src="https://github.com/user-attachments/assets/f35944fb-08f4-44ae-bcf7-4802c50dbeaa" /><br>

Some other thing I read: <br>
<img width="476" height="53" alt="image" src="https://github.com/user-attachments/assets/ab9359e5-8d1f-4830-ba36-1f7cdc3bd0c1" />

### 16/5
Was confused about this code, added to move to house hold detail page on clicking on a household: <br>
<img width="755" height="29" alt="image" src="https://github.com/user-attachments/assets/02167752-12f6-4e86-ac17-e7908d96074c" /><br>
Our page is structured like this: <br>
<img width="517" height="278" alt="image" src="https://github.com/user-attachments/assets/008e7e38-7c04-48e3-a065-e1c609cedfed" /><br>
<img width="565" height="262" alt="image" src="https://github.com/user-attachments/assets/051f58ca-26ed-4390-9331-acb2e1449dc7" />

### 24/5
When creating a binding context inside a content page(publication.xaml), we need to define that binding context in its correspinding xaml.cs file. Otherwise the button click wont work.

### 30/05
An instance of Data Transfer Object (DTO) inside the app in the form of helper class. A helper class exists purely to help the UI display data in the right shape. It's not stored in the database — it's built in memory by combining data from two tables.

Subscription model only stores the publication id init. But if we need to show the list of subscriptions a household has subscribed to. showing just the id of manorama is useless. So we need the publication name as well. FOr this we do the DTO adjustment. 

### 08/06 -
We have the billing logic ready now. Noticed that UI is not mobile friendly and doesnt enable scrolling. Need to work. We get a runtime exception upon tryin to generate the bill. This prolly because we forgot to create the billing page. 

### 19/06- 
This run time error was bcos of mistake in date format: 

GenerateBillAsync failed: Year, Month, and Day parameters describe an un-representable DateTime.
Stack:    at System.DateTime..ctor(Int32 year, Int32 month, Int32 day)
   at PaperAgent.Services.BillingService.GenerateBillAsync(Int32 householdId, Int32 month, Int32 year) in D:\PaperAgent\PaperAgent\Services\BillingService.cs:line 24
Exception thrown: 'System.NullReferenceException' in System.Private.CoreLib.dll

### 1/7/26

Bugs listed:
delete a publication - resolved<br> 
even of 31 or 28, 29 - fixed price ; we can make if all days delivered then root price - resolved<br>
search households<br>
disable default pause dates - expected behaviour of that cntrl<br> 
Display success msg upon adding pause - resolved<br>
add bulk insert of households<br>
Subscriptions label should come on adding subscription only- resolved<br>

Tried adding publication price per month. Since there is a schema change, uninstalled app and re-ran -> Throws a run-time error. Changed all dependencies. Claude expired did without reference. Need to re-check

### 12/08
We are adding route based grouping on the households. Similar to the publications page, we are creating a routes page to add the route. The add route button was not working. 
Things to consider when a button is not working. 
1) Is the binding context set correctly inside the xaml page and its code behind file (xaml.cs file)
2) Is the relay command given as Async
3) Is the page registered inside maui.program.cs as transient or singleton. 

### 15/08

Had this issues inside the RoutePage.xaml - 
1)The delete button for each route had CommandParameter set as Id of the route. Mean while the deleteroute relay command was expecting route as parameter. This caused a mismatch. Now, inside the xaml, we pass the entire route object as paramenter instead of the id alone. 
2) For the GoToRoute navigation command also, we were passing the entire route object as parameter from the xaml (which was not necessary since GoToRoutes takes no argument - in the householdpage view model.)

### 17/8
[ObservableProperty] — OnPropertyNameChanged Hook

When we declare an [ObservableProperty], the CommunityToolkit automatically generates a partial method hook that fires every time that property changes. We implement the other half.
The rule — parameter type always matches the property type: Example as below

[ObservableProperty]
private Route _selectedRoute;

The toolkit generates a hook with this exact signature:

partial void OnSelectedRouteChanged(Route value);

### 02/9
To create APK for downloads -> Chnage the environment to release -> In terminal "dotnet publish -f net10.0-android -c Release" -> Go to the location "D:\PaperAgent\PaperAgent\bin\Release\net10.0-android\publish" to find the signed apk file. Share it with ppl ❤️
---
name: "IntraWeb Framework Patterns"
description: "Stateful web development patterns using IntraWeb with FreePascal/Lazarus — UserSession, TIWAppForm, thread safety, and design."
alwaysApply: false
---

# IntraWeb Framework — Skill

Use this skill when developing or modernizing Web applications using the **IntraWeb** framework in **FreePascal / Lazarus** projects.

## 1. Context and Usage
- **IntraWeb** is a stateful Web framework, broadly compatible with Lazarus.
- Each connected user has a dedicated session that lives in memory on the server.
- The development paradigm is very similar to traditional desktop development (drag-and-drop components), but running in the browser ("Web VCL/LCL").

## 2. Mandatory Patterns

### Data Access and Global Variables (Forbidden)
IntraWeb is natively multithreaded (one thread per request) and stateful (one continuous session per user). 
- ❌ **NEVER** declare or access Database Instances (`TSQLConnection`, `TSQLQuery`), REST Connections or context variables in form units (`unit`) as globals in the `var` section. 
- This causes state crossover (Cross-Session Data Leak) where one user changes and sees another user's data.
- ✅ **ALWAYS** use the global `UserSession` object (usually provided by the `UnitUserSession` unit or via the `UserSession()` method) to store properties related to the logged-in user, such as `UserId`, `Role`, or `TenantId`.
- Create isolated `DataModule` instances (e.g. `TdmDatabase`) at the point of use in the thread, or bind a dedicated one to the `UserSession` scope.

### Forms
- ❌ **NEVER** use LCL inheritance (`TForm`) when building a Web screen.
- ✅ All forms in the project must inherit from `TIWAppForm`.

## 3. Instantiation and Cleanup
Forms in IntraWeb are created tied to the web application by calling `.Create(WebApplication)`.
Avoid freeing forms "blindly" with `.Free` in the code-behind unless it is a strictly isolated popup architecture. The IntraWeb server's own lifecycle manager will collect them when the session or form is discarded via the `Release` method.

## Login and Session Best-Practice Example

```pascal
procedure TIWFormLogin.IWButtonLoginClick(Sender: TObject);
var
  LUserService: IUserService;
  LUser: TUser;
begin
  LUserService := TUserService.Create(TThreadDBFactory.GetConnection);
  
  LUser := LUserService.Authenticate(IWEditUser.Text, IWEditPass.Text);
  if Assigned(LUser) then
  begin
    // Store in UserSession so the state is kept between requests
    UserSession.LoggedUserID := LUser.Id;
    UserSession.TenantID := LUser.TenantId;
    
    // Release the login screen
    TIWFormDashboard.Create(WebApplication).Show;
    Release;
  end
  else
    WebApplication.ShowMessage('Access Denied');
end;
```

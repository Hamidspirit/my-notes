
```typescript
const DashboardPage = lazyRouteComponent(() => import('./pages/dashboard'));

const ResumePage = lazyRouteComponent(() => import('./pages/resume/Information'));

const AwardPage = lazyRouteComponent(() => import('./pages/resume/Awards'));

const EducationPage = lazyRouteComponent(() => import('./pages/resume/Education'));

const CoursePage = lazyRouteComponent(() => import('./pages/resume/Courses'));

const SoftSkillsPage = lazyRouteComponent(() => import('./pages/resume/SoftSkills'));

const HardSkillsPage = lazyRouteComponent(() => import('./pages/resume/HardSkills'));

const ExperiencePage = lazyRouteComponent(() => import('./pages/resume/Experience'));

const JobOfferPage = lazyRouteComponent(() => import('./pages/jobs/JobOffers'));

const JobOpportunitiesPage = lazyRouteComponent(() => import('./pages/jobs/JobOpportunities'));

const CompanyPage = lazyRouteComponent(() => import('./pages/companies/Companies'));

// ============================================

// SubHeaders (Lazy Load)

// ============================================

const JobsSubHeader = lazyRouteComponent(() => import('./subheaders/JobSubHeader'));

const ResumeSubHeader = lazyRouteComponent(() => import('./subheaders/ResumeSubHeader'));

const AwardsSubHeader = lazyRouteComponent(() => import('./subheaders/AwardSubHeader'));
```


hr link tasks :

in this pages i will get the api working.
i need to make sure there is a working hooks for requesting data or mutating data.

here i will document what is actually i did and map out each pages requests.

## AWARD page

*Note*: صفحه بدون احراز هویت باز میشه


```typescript
const AwardPage = lazyRouteComponent(() => import('./pages/resume/Awards'));
```

 endpoint for adding awards:
 method POST
 ```
 /DesktopModules/Freelancer/api/Award/Add
 ```

request data:
```
{

"Title":"old test",

"Date":1400,

"Description":" description",

"City":380,

"Country":1308,

"FileId":69570

}
```

response data:
```
{

"data": 14037,

"msg": null,

"IsSucces": true

}
```


endpoint for editing awards:
method PUT

```
/DesktopModules/Freelancer/api/Award/Edit
```

request data:

```
{

"Id":14017,

"Title" :"new ",

"Date" :1402,

"Description" :"test",

"FileId":69557

}
```

```

```

endpoint for deleting award:

```
/DesktopModules/Freelancer/api/Award/Delete?id=14017
```

s
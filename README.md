# PCWA Senior Scam Awareness Simulator

The simulator helps older adults recognize scams and practice safer responses.
Learners review simulated messages, calls, or websites, make choices, and see
feedback and outcomes. The interface includes keyboard controls, adjustable
text, transcripts, and labeled stage progress.

The supported entry point is [AccessiblePrototype.aspx](PrototypeWebApp/AccessiblePrototype.aspx).
The app uses ASP.NET Web Forms, Visual Basic, and .NET Framework 4.7.2.
JavaScript runs scenarios in the browser. The XML catalog lists the scenarios,
and each scenario file defines its routes and content. The app can also be
built as a static package.

## Run locally

Install Git and Visual Studio 2022 on Windows with the **ASP.NET and web
development** workload, IIS Express, and .NET Framework 4.7.2 developer tools.

```powershell
git clone https://github.com/nolanhills/PCWA-INTERNSHIP-SUMMER26.git
cd PCWA-INTERNSHIP-SUMMER26
```

1. Open [PrototypeWebApp.sln](PrototypeWebApp/PrototypeWebApp.sln).
2. Restore NuGet packages and build the Debug configuration.
3. Start **IIS Express**. Open its site root or `/AccessiblePrototype.aspx`.
   The configured URL is [https://localhost:44310/](https://localhost:44310/).

## Enabled scenarios

1. Bank Fraud Scam
2. Grandchild Emergency Scam
3. Tech Pop-Up Scam
4. Package Delivery Text Scam
5. Online Romance Scam
6. Fake Charity Scam
7. Social Security Scam
8. Sweepstakes Prize Scam
9. Medicare Benefits Scam
10. Home Repair Scam

The [catalog](PrototypeWebApp/prototypes/scenarios.xml) controls this list.
[Media](PrototypeWebApp/media/) contains 95 MP4s. Artifacts and transcripts
support scenes with or without video.

## Developer resources

| Topic | Start here |
| --- | --- |
| App source | [Page and project](PrototypeWebApp/), [JavaScript](PrototypeWebApp/Scripts/), and [CSS](PrototypeWebApp/Content/) |
| Development workflow | [Contributing](CONTRIBUTING.md) |
| Runtime and accessibility | [Architecture](docs/ARCHITECTURE.md) and [accessibility reference](PrototypeWebApp/ACCESSIBLE-PROTOTYPE.md) |
| Scenario changes | [XML guide and checklist](PrototypeWebApp/SCENARIO-XML-GUIDE.md) |
| Build and packaging | [Deployment](docs/DEPLOYMENT.md) |
| Reviewed baseline and Book 2 | [Project status](docs/PROJECT-STATUS.md) |

Created by Nolan Hill. Developed by Nolan Hill, Will, Joe, and Ari through the
PCWA internship program at Pennsylvania Highlands Community College.

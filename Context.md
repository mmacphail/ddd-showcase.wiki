Explain why the system exists and how is it used.
Explain the system main responsabilities.



Example system context diagram

```mermaid
    C4Context
      title System Context diagram for Internet Banking System
      Enterprise_Boundary(b0, "BankBoundary0") {
        Person(customerA, "Banking Customer A", "A customer of the bank, with personal bank accounts.")
        Person(customerB, "Banking Customer B")
        Person_Ext(customerC, "Banking Customer C", "desc")

        Person(customerD, "Banking Customer D", "A customer of the bank, <br/> with personal bank accounts.")

        System(SystemAA, "Internet Banking System", "Allows customers to view information about their bank accounts, and make payments.")

        Enterprise_Boundary(b1, "BankBoundary") {

          SystemDb_Ext(SystemE, "Mainframe Banking System", "Stores all of the core banking information about customers, accounts, transactions, etc.")

          System_Boundary(b2, "BankBoundary2") {
            System(SystemA, "Banking System A")
            System(SystemB, "Banking System B", "A system of the bank, with personal bank accounts. next line.")
          }

          System_Ext(SystemC, "E-mail system", "The internal Microsoft Exchange e-mail system.")
          SystemDb(SystemD, "Banking System D Database", "A system of the bank, with personal bank accounts.")

          Boundary(b3, "BankBoundary3", "boundary") {
            SystemQueue(SystemF, "Banking System F Queue", "A system of the bank.")
            SystemQueue_Ext(SystemG, "Banking System G Queue", "A system of the bank, with personal bank accounts.")
          }
        }
      }

      BiRel(customerA, SystemAA, "Uses")
      BiRel(SystemAA, SystemE, "Uses")
      Rel(SystemAA, SystemC, "Sends e-mails", "SMTP")
      Rel(SystemC, customerA, "Sends e-mails to")
```







A context section should be the first section of the software documentation and simply used to set the scene for the remainder of the document.

# Intent
A context section should answer the following types of questions:

What is this software project/product/system all about?
What is it that's being built?
How does it fit into the existing environment? (e.g. systems, business processes, etc)
Who is using it? (users, roles, actors, personas, etc)
Structure
The context section doesn't need to be long; a page or two is sufficient and a [context diagram](https://web.archive.org/web/20210625091042/https://structurizr.com/help/system-context-diagram) is a great way to tell most of the story.

# Motivation
It's surprisingly common to see software documentation that doesn't start by setting the scene and, 30 pages in, you're still none the wiser as to why the software exists and where it fits into the existing IT environment. A context section doesn't take long to create but can be immensely useful, especially for those outside of the team.

# Audience
Technical and non-technical people, inside and outside of the immediate software development team.

# Required
Yes, all software documentation should include an initial context section to set the scene.
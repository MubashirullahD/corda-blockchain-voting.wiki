
 
Software Design Specification
(SDS)

BlockChain based Voting System 
    

Version 1.0
Prepared by 

M. Mubashirullah Durrani
Muhammad Mustafa
Bilal Khalid
Muhammad Nouman Javaid

Contents
1.	Introduction	4
1.1	System Purpose	4
1.2	System Scope	4
1.3	Definitions, Acronyms, and Abbreviations	4
2.	System Overview	4
3.	Analysis Model	5
3.1	Interface Objects	5
3.1.2	Acquaintance Association interface objects	6
3.1.3	Containership	6
3.1.3.2	Add Interface	7
3.1.3.3	Update Interface	7
3.1.3.4	Delete Interface	8
	8
3.2	Sub System Diagram	10
3.3	Control Objects	11
4.	Design Model	14
4.1	Use case diagram	14
4.2	Class diagram	14
4.3	Sequence Diagrams	14
4.3.1	Database Population	14
4.3.2	Policy Evaluation	19
4.3	Communication  Diagrams	21
4.3.1	Database Population	21
4.4	Activity Diagrams	24
4.5	State machine diagram	24
4.6	Deployment Diagram	24
4.7	Component Diagram	24
4.8	Package Diagram	24


Introduction
System Purpose

The purpose of this system is digitalize the Ballot based voting system using the latest modern technology, in the hope of obtaining better efficiency, cost effectiveness and more importantly transparency and authenticity in all voting transactions like vote casting, authentication and vote tallying.
System Scope

The scope of this system is to provide a desktop based digital voting system that uses  blockchains to record voting related transactions. This system will ensure the legitimacy of the voting process.

System Overview

The final product is implemented as a cross-platform java based desktop app that is connected to the servers holding the database and the blockchain nodes. The major components of the system are Voter Authentication, Vote Casting and Vote tallying. The system is designed to have duel authentication, using both the CNIC number and fingerprint scan of the voter to commit voting transactions.














Design Model
Use case diagram  
Use case Description 
Each voting term, election commission sets up a new instance of voting in the blockchain and adds new candidates and voters that will be participating. Once elections are complete, they will have the honor to initiate tallying of votes.
Polling Officers select the mode the voters can use. Verification mode to make sure voters are in the database and voting verification, a second-time verification to make sure the user was both eligible and has voted no more than once.
Voters will verify themselves through CNIC for first faze and through fingerprint when voting, for double authentication.

Trigger 
Verification mode started
Voting mode started
Actors
Election Commission
Polling Officers
Voters
Preconditions
A new instance of blockchain has been set up with new candidates for the term.
Goals
All voters verified
No one votes twice by checking authentication
All transactions recorded and immutable
Convenience 
Alternatives
Voter not in registered voters database.
Voter already casted vote once.








Class Diagrams















Sequence Diagrams
 Data Entry of Voters and Candidates
 


             


3.3.2 Voting Mode

3.3.2.1 Voters’ Verification

       



















3.3.2.2 Vote Casting






















3.3.3     Vote Counting

























3.4 Communication  Diagrams

Draw communication diagrams for your system. Here are few examples added for you. 
3.4.1 Database Population
3.4.1.1 Manage Action




















3.4.1.2 Manage Environment 























3.4.1.3 Manage Resource
















3.4.1.4 Manage Subject



3.5 Activity Diagrams 





















3.6 State machine diagram 









3.7 Deployment Diagram




3.8 Component Diagram































3.9 Package Diagram



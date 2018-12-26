Software Requirements Specification
 [Project : BlockChain Based Voting System]




Group Members:
M.Mubashirullah Durrani
Muhammad Mustafa
Bilal Khalid
Muhammad Nouman Javaid













1. 	Introduction
1.1 	Purpose
The purpose of this documentation is to make the system features, interfaces, functional and non-functional requirements for an Online National Election Voting System easy to comprehend. It is in fact a java-based an E-voting Desktop software system. This document covers almost all the basic criteria, features, specifications and tools etc. required to build this system and also describes the scope our product. It applies to the initial version (release 1.0) of the “Electronic Voting System” software package.

1.2 	Document Conventions
The sets of conventions which have been followed while writing this document are:
          Font               	  	Times New Roman
·         Fonts Size    		11 size (text ),	16 size (Headings),  13 size (Subheadings)
·         Highlighting   	 	none.
·         Bullet               		Main Points
         System: refers to the software system that is set up for the purpose of holding the elections.
         User: The company for which the software is developed.
         End User: The person using the software sitting in front of the computer.

1.3 	Intended Audience and Reading Suggestions
Following are few audience intended for this document:
The intended audience of this document is the potential end user. In order to have the exactly what they have to expect from the system, right inputs and outputs and response in error situations.


The document may also serve as a reference guide to the developers of the system. Thus making feasible for the team to get familiar with the idea of the project that also fulfills  requirements provided in this document.


It also aims at the testers and debuggers to make sure that the team project is in right direction fulfilling the requirements provided in this document.


For Teachers and students 


For Content writers 


The document is a continuous stream of data so I prefer it to read from top to bottom in given sequence.	 
1.4  Product Scope
A blockchain based voting system is being developed to replace the current ballot box based system that requires manual effort. Digital voting systems already exist, but they are not blockchain based. The benefits of blockchain is that it allows for a system that is semi or fully decentralized. With this technology, we hope to overcome the cases of vote rigging allegations. Blockchain allows for transparency and the countries utilizing this software for their national votings will reap the benefits of fairness. 
This software is only designed for national elections.
It is based on two important aspects:
      Transparency 
      Credibility

1.5 	References
https://www.theguardian.com/technology/2015/mar/30/why-electronic-voting-is-not-secure
http://homepage.divms.uiowa.edu/~jones/voting/congress.html


2. 	Overall Description

2.1 	Product Perspective
This system is to revolutionize  the existing voting system of our country by providing the facility of online voting at the polling station.This system will be the part of  the national election process , the basic requirements of the election  process are privacy, accuracy and security. Our system in addition to fulfilling the basic requirements of the process , improves the efficiency of election process by reducing the overall time taken to cast the vote and extract the final results. As we are using blockchain to implement the system, it restricts the tampering of any third person in vote counting.

					Election process


2.2 	Product Functions
The major functions of system include 
Register candidates taking part in the election
Register voters eligible to vote
Initiate the election process 
Verify the voters identity
Take voting inputs from all polling booths
Calculate the final voting result 

2.3 	User Classes and Characteristics
There will be a candidate Registration  class (most important) which the higher authorities will use to add the eligible candidates for election. 
A voter Registration class to register the voters  eligible to vote. 
A verification class to verify voters at the time of election. 
Voting and blockchain class to handle the voting process,this class is also important to as this insure the security of the system. The voting class will be most used. 
A result class to calculate the final results. 
2.4 	Operating Environment
This system is to be used in the polling stations and election commission offices. As it’s a java based desktop application ,it will operate on any PCs or laptop with the JRE (Java Runtime Environment) installed.
 2.5 	Design and Implementation Constraints
There is network constraint to verify the voters at the time of election . Another implementation constraint may be the integration of fingerprint sensor made by different producers. Storage available limits the size of data to be stored for each voter.
2.6 	User Documentation
As the system will be used by voters and the administrators .So there will a stepwise user-specific tutorial to explain the usage of system. There will be  a option to watch demo video and a link to documentation.
2.7 	Assumptions and Dependencies
2.7.1  Assumptions
The voter  visits polling station to cast the vote 
There is  a PC available in polling station with capability to run java programs (JRE installed)
There is working internet connection to make connectivity with the database
Fingerprint pattern of every person is present in national database
2.7.2  Dependencies
A fingerprint sensor as external hardware device
A fingerprint input interface
Reusable code for comparing the fingerprint input with the present database.
Hashing algorithms to be used to create key for blockchain.
Tbd





3. 	External Interface Requirements
3.1 	User Interfaces
The system must provide a user interface for all types of users (administration and voters). 
A quick review of such an interface is given below:
Use case 0: Welcome screen for the Administrator
Use case 1: Creating the Voters Database
Use case 2: Modify the voters databases
Use case 3: Delete the Voters’ database
Use case 4: Creating the Election Instance
Use case 5: Modify the Posts
Use case 6: Modify the Candidates
Use case 7: Modify the Election Time
Use case 8: Deletion of the election instance
Use case 9: The Voting on the Voter’s end

3.2 	Hardware Interfaces
The hardware interfaces to this software system are:
        Computer system   
         Fingerprint Scanner.
3.3 	Software Interfaces
It’s a java based Desktop application installed at the PCs in polling stations.
The software ask for voter details(fingerprint) and generates a specific key with encrypted data for each candidate info and store it at varies blocks (where each block serve as a ledger system).
The software establishes a P2P connection between the nodes in the network for the consensus mechanism.
The system will be updating data on the distributed ledger servers.

3.4 	Communications Interfaces
 This system with its components establishes a P2P communication with various nodes on the network
By design, a blockchain is resistant to modification of the data.
The system should also use standard protocols(HTTPS, IP/TCP) for secure transactions between the voter and the system through the internet


4. System Features
4.1 Voter Verification
4.1.1
This is a high priority feature. Once a voter places there thumb or forefinger(of either left or right hand) on the fingerprint scanner, the system should be able to identify through searching the database, the identity of the voter. Through this verification, the registration status of the voter is confirmed.
Ratings:
Cost: 2 (Between Rs 7,500 to Rs 12,000)
Benefit: 9
Penalty: 9
Risk: 9
4.1.2
User enters polling station.
Polling agent views CNIC and permits access to Verification station
User places appropriate finger (Thumb or Forefinger of either hand) on scanner
Polling agent confirms verification status of voter registration and identity
Based on the result, the voter either moves forward or exits the station

4.1.3
REQ-1: Connects to the fingerprint database
REQ-2: Accepts fingerprint input from voter
REQ-3: Maps voter input to database
REQ-4: Displays status of verification

4.2 Voting 
4.2.1
The core process of our system that involves the use of blockChain. In this mode, the user can select candidates they want to elect. This feature is high priority. 
Ratings:
Cost: 3
Benefit: 9
Penalty: 9
Risk: 9
4.2.2
The End User selects this mode on the PC 
The PC can now be used for voting
Voters select the desired candidates
Voter stamps the selection with fingerprint
System acknowledges the selection


4.2.3
REQ-1: System verifies fingerprint one more time before stamping
REQ-2: The verification checks for voter registration and vote casting status
REQ-3: It prompts for rescan if the fingerprint is not located in the database
REQ-4: It displays illegal for 5 seconds if the user has already voted once
REQ-5: Vote casting acknowledgement should not take more than 10 seconds
4.3 Vote Counting 
4.3.1
The voting system is based on blockchain. Once a vote is registered, it is immutable. Since each vote updates the ledger which is maintained on a decentralised distributed system, we can display the summary of the results in real time, or once when the voting ends.  
Ratings:
Cost: 1
Benefit: 9
Penalty: 8
Risk: 9
4.3.2
End User starts the program
End User selects the ‘Vote Counting mode’
The results tally on their own 
Graphical representation of results is displayed

4.3.3
REQ-1: The counting process should not take more than an hour.
REQ-2: The results should not mix up the candidates
4.4 Election Instance
4.4.1
Every National Election will have its own candidates running for office and the people who will be voting that year. To cater for this, a new instance will have to be made whereby the candidates to be elected are added and vote registration, meaning the people who will vote that year will be added.
Ratings:
Cost: 4
Benefit: 5
Penalty: 7
Risk: 7

4.4.2
End User starts the Election program on PC
End User selects ‘Election Instance’ mode
End User selects ‘Candidate Addition’ or ‘Voter Addition’
End User adds relevant data 
4.4.3
REQ-1: This mode has selective access to End Users
REQ-2: The data can be added one by one or in bulk by connecting it to a database

4.5 Process Selection
4.5.1
End User is presented with four states in which the system can be configured:
 Vote Verification
 Voting
 Vote Counting
 Election Instance
 The selection of the state will configure the computer to run that functionality of the system. 
Ratings:
Cost: 2
Benefit: 3
Penalty: 5
Risk: 7

4.5.2
End User runs the program on dedicated PC or Laptop
The system displays graphically three modes to operate in
End User selects the desirable mode
The program runs in that functionality for the desired duration of the End User
4.5.3
REQ-1: Displays application modes
REQ-2: Accepts End User Input either through mouse pointer or through keyboard.
REQ-3: Maps End User input to modes
REQ-4: Runs the appropriate mode


5. 	Other Nonfunctional Requirements
5.1     Performance Requirements
Response Time: Keeping in mind the political system and its complications in case of delayed result, the system should be able to produce correct judgement by end of polling. That is testable time duration of maximum 3-5 hours.
Scalability: As the voting system will be implemented most probably in the general elections, it should be able to cope with massive usage of voters in rush hours. For example : managing to hundreds of users at time, its efficiency should not drop such that, the system takes more than 5 seconds to verify voters.
Interoperability: As our system is a java based desktop app, it should operate with same efficiency in all operating systems.
5.2 	Safety Requirements
As this product has practical implications at Government scale, there have to have several safety criterias that have to fulfilled. Some of them are listed below:
The room containing main servers should be fully air conditioned to prevent the system from overheating.
The availability of electricity should be ensured and “Electric Hazard” safety signs should be placed on all sensitive devices.
In order to safe the system from any fire hazard, precautionary measures should be tested and put in place including emergency exits e.t.c.
 In case of any unexpected problem with the database storage, there should be a backup storage available so that the precious data involving customers is not wasted.

5.3 	Security Requirements
The system will be embedded with a trustworthy and verified antivirus software to keep it safe from hacking attempts.
Only authorized voters will have access to the system based on correct fingerprint mapping. We will use a fingerprint scanner to make sure only those verified users whose information is stored in the central database will be eligible to access the system.
5.4 	Software Quality Attributes
Correctness: The system should be able to do correct mapping of output to user’s input almost 100% of the time.
Robustness:  In case of any unexpected error , the system will have to ability to repair and restore its content quickly. 
Usability: The interface will be easy to use for the regular as well as naive internet users. At least 8 out of the 10 customers should be able to comfortably vote using this system.
Maintainability: The system will preserve qualities which will ensure that it maintains its current state and avoids the need for extensive repairing. Restart should not take more than 10 seconds.

6. 	External Requirements
The system should strictly follow the “one vote for voter” policy implemented worldwide. Any attempt to cast the vote twice will never will be allowed.
In accordance to the international laws, the voters are completely independent to express their choice. Any attempt by a political party or independent candidate to influence the voters through this system is direct violation of this law.
The security risks faced by the voters will have to be minimized during the voting process. System will be fully equipped with anti-hacking mechanisms to make sure that no external factor can influence the selection of a government.
In many countries, the overseas nationally holders are also eligible to participate in the voting process. So the database of our system will not be limited to be the local residents.
In some cases such as Presidential elections of America, different states have different weightage of electoral votes allocated to them. For example Florida is considered as a swing state whose combined votes have significantly greater importance than some other states. In this perspective, the system will have to be able to calculate the total percentage of votes of candidates.

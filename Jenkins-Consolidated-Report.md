### Prepration:
1. jenkins Groovy plugin
2. Create properties file : /home/testadmin/automation/ConsolidatedEmailReport.xml
3. Create Free style Job
4. Build Step
   Choose Option:  Execute System Groovy Script
   Choose Sub option: Groovy Command
5. Paste Following Script
6. Crate Job with "monitoring" substring

### Create properties file
cat consolidatedEmailReport.properties
##########Email Properties ###########
from_email=noreply@test.domain.com
to_email="rpenumalli@test.domain.com"
cc_email="krishna@test.domain.com"


>>>> Script :
import javax.mail.*
import javax.mail.internet.*
import jenkins.model.*
import java.text.SimpleDateFormat
import java.util.*;
import java.util.Calendar;
import org.apache.tools.ant.Project
import org.apache.tools.ant.ProjectHelper

def env="PRD1";

SimpleDateFormat sdf = new SimpleDateFormat("EEE MMM dd HH:mm:ss z yyyy");
sdf.setTimeZone(TimeZone.getTimeZone("EST"));
def  d=new Date();
def currentTime=sdf.format(d);
def monitoringStartTime=trim(d); 

def totalMonitoringJobs=0;
def testSuiteIndex=0;
def passedTestSuiteCount=0;
def failedTestSuiteCount=0;
def passedJobsList=[];
def failedJobsList=[];
def totalJobsList=[];

println "Monitoring Start Time:        "+monitoringStartTime ;
println  "Monitoring Current Time:      "+currentTime;

def matchedJobs = Jenkins.instance.items.findAll { job ->
    		job.name =~ /Monitor/
}

println "*********************************************************************************"
       println "Total Monitoring Suites Count:"+matchedJobs.size();
       totalMonitoringJobs=matchedJobs.size();

println "***********************************Listing all Available Monitoring Projects**********************************************"
    def index=0;
     matchedJobs.each { job ->
               index=index+1;
    		println index+". "+job.name;
                totalJobsList<<job.name+"\n";
	}
    println "*********************************************************************************\n\n"

println "********************************Todays Execution Summary Results***************************************"
 matchedJobs.each { job ->
   def numbuilds = job.builds.size()
  if (numbuilds == 0) {
       println '  -> no build'
       return
  }
   def lastbuild = job.builds[0]
       Calendar cal1 = Calendar.getInstance();
        Calendar cal2 = Calendar.getInstance();
        cal1.setTime(monitoringStartTime);
        cal2.setTime(lastbuild.getTime());


if (cal2.after(cal1)) {
           testSuiteIndex=testSuiteIndex+1
            def rightPadding=50;


String jobName= job.name;
int requiredPadding=50-(jobName.size());
while(requiredPadding>0){
       jobName=jobName+" "
       requiredPadding--;
} 

def jobInfo=jobName+'\tlastbuild: ' + lastbuild.displayName + ' = ' + lastbuild.result + ', time: ' + lastbuild.getTime();

String latestbuildStatus=lastbuild.result;
     if( latestbuildStatus.equals("SUCCESS")){
                 passedTestSuiteCount=passedTestSuiteCount+1
                 //println "Found a Success Project"
                 jobInfo="\t\t"+ passedTestSuiteCount+" . "+jobInfo
                passedJobsList.add(jobInfo)
        }
     if( latestbuildStatus.equals("FAILURE")){
                 failedTestSuiteCount=failedTestSuiteCount+1
                   jobInfo="\t\t"+ failedTestSuiteCount+" . "+jobInfo
                 failedJobsList.add(jobInfo)
        }
    }

}

String passedJobsInfo= passedJobsList.join("\n")
String failedJobsInfo= failedJobsList.join("\n")

//totalMonitoringJobs=totalMonitoringJobs-1; // reducing Jenkins Monitoring Job From Total Count
//testSuiteIndex=testSuiteIndex-1;


def jobsList ="";
def jobIndex=0;
totalJobsList.each{
     jobIndex=jobIndex+1;
     jobsList=jobIndex+". "+jobsList+it

}


String cumulativeStatus="PASS"
if(failedJobsList.size()>0){
    cumulativeStatus="FAIL"
}


String  emailBody=""" 
     *******************************Todays Cumulative Test Execution Summary Report*****************
     \tMonitoring Start Time:\t\t${monitoringStartTime} 
     \tReport Genretated Time:\t${currentTime}
     \tTotal Monitoring Jobs Count Scheduled to run in Monitoring Window:  ${totalMonitoringJobs}
     \tTotal Jobs Executed Today(As of Now): ${testSuiteIndex}
     \tTotal Jobs Passed Today(As of Now):    ${passedJobsList.size()}
     \tTotal Jobs Failed Today:(As of Now):     ${failedJobsList.size()}
     \tCumulative Result: ${cumulativeStatus}
    ***********************************************************************"""+"\n\n\t----->>>>>Failed Jobs Count: ${failedJobsList.size()} \n"+failedJobsInfo+"\n\n\t----->>>>>Passed Jobs Count: ${passedJobsList.size()}\n"+passedJobsInfo+"\n\n"

println emailBody;
String subject="${env} Jenkins Server:[ ${cumulativeStatus}]  ${currentTime}:  Cumulative Test Execution Summary Report";

//Executing Ant Script Via Groovy
def antFile = new File("/home/testadmin/automation/ConsolidatedEmailReport.xml")  
def project = new Project()  
project.setUserProperty("email.subject",subject);
project.setUserProperty("email.body",emailBody);
project.init()  
ProjectHelper.projectHelper.parse(project, antFile)  
project.executeTarget(project.defaultTarget); 
assert (cumulativeStatus.equals("PASS")): " one or More Jenkins Jobs Failed"

 public static Date trim(Date date) {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        calendar.set(Calendar.SECOND, 0);
        calendar.set(Calendar.MINUTE, 0);
        calendar.set(Calendar.HOUR_OF_DAY, 4);
        return calendar.getTime();
    }

def padRight(String s, int n) {
     String.format("%1-" + n + "s", s);  
}
String msg=""
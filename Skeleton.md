
````javascript

 // start aaJs, version,speed,proc
 window.onload=function() { aa.mainStart(1,30,myProc); aa.mainRun(); };

 
 function myProc ()
 {
 switch(aa.main_state.stage)
  {
  case 0:
  aa.mainStageSet(20);
  break;

  case 20:
  if(aa_ms_running<500) { break; }
  aa.mainExit(10);
  break;
  }

 }

````



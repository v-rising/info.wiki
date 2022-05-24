Type: <>c__DisplayClass_TestCollecitonChecks_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0
	System.Void OriginalLambdaBody()

		UnityEngine.Debug.Log("Running bursted job") //(Object message)

		if (constant15 != 2)

		    if (constant15 != 4)

		        if (constant15 == 6)
		            ulong local2 = 0

		            ProjectM.ServerConsoleCommandSystem.TestCollectionChecks2()
		            return
		        endif
                
		        Unity.Entities.Entity singletonEntityWithoutPrefabGuid = this.singletonEntityWithoutPrefabGuid

		        ProjectM.PrefabGUID item = .Item

		        System.String string = System.String.Format("Issue - fetched PrefabGUID with no exception. PrefabGuid: {0}", item) //(String format, Object arg0)

		        UnityEngine.Debug.Log(string) //(Object message)
		        return
		    endif
            

		    UnityEngine.Debug.Log("#if SLS_COLLECTIONS_CHECKS") //(Object message)
		    ulong local9 = 0

		    ProjectM.ServerConsoleCommandSystem.TestCollectionChecks()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass1_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGuid = displayClass.getPrefabGuid
		this.mode = constant1
		Unity.Entities.LookupCache m_Cache = displayClass.getPrefabGuid.m_Cache
		Unity.Entities.Entity singletonEntityWithoutPrefabGuid = displayClass.singletonEntityWithoutPrefabGuid
		this.getPrefabGuid = getPrefabGuid
		this.singletonEntityWithoutPrefabGuid = singletonEntityWithoutPrefabGuid
		this.getPrefabGuid.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass1_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGuid = this.getPrefabGuid
		displayClass.mode = constant1
		Unity.Entities.LookupCache m_Cache = this.getPrefabGuid.m_Cache
		Unity.Entities.Entity singletonEntityWithoutPrefabGuid = this.singletonEntityWithoutPrefabGuid
		displayClass.getPrefabGuid = getPrefabGuid
		displayClass.singletonEntityWithoutPrefabGuid = singletonEntityWithoutPrefabGuid
		displayClass.getPrefabGuid.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServerConsoleCommandSystem componentSystem, ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass1_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0
	static System.Void RunWithoutJobSystem(System.Void* jobData)
		ulong local1 = 0

		System.Boolean isEnabled = Unity.Burst.BurstCompiler.IsEnabled

		if (isEnabled != False)
		    System.IntPtr deferredCompilation = ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0/ProjectM.RunWithoutJobSystem_0000023D$BurstDirectCall.DeferredCompilation

		    System.Void* iLPPMethodFunctionPointer = Unity.Burst.BurstCompiler.GetILPPMethodFunctionPointer(deferredCompilation) //(IntPtr ilppMethod)
		    ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0/ProjectM.RunWithoutJobSystem_0000023D$BurstDirectCall.Pointer = iLPPMethodFunctionPointer
		    System.IntPtr pointer = ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0/ProjectM.RunWithoutJobSystem_0000023D$BurstDirectCall.Pointer

		    if (pointer != 0)
		    endif
            

		    ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0.RunWithoutJobSystem$BurstManaged(jobData) //(Void* jobData)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return



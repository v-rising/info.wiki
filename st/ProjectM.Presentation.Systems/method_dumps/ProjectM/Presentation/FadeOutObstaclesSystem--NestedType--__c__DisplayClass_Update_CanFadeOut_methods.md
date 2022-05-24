Type: <>c__DisplayClass_Update_CanFadeOut


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut
	System.Void OriginalLambdaBody()

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		if (nativeArray > 0)
		    System.Void* local4 = nativeArray.m_Buffer

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            ProjectM.Presentation.FadeOutInfrontOfUnit item = .Item

		            ProjectM.Presentation.CanFadeOut item2 = .Item

		            if (item != 0)
		            else
		            endif
                    

		            .set_Item()
		        endif
                

		        if (item == 0)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut
	System.Void ReadFromDisplayClass(ProjectM.Presentation.FadeOutObstaclesSystem/<>c__DisplayClass9_0& displayClass)
		Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> uniqueHitsHashSet = displayClass.uniqueHitsHashSet
		Unity.Entities.LookupCache m_Cache = displayClass.getFadeOutInFrontOfUnit.m_Cache
		this.uniqueHitsHashSet = uniqueHitsHashSet
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.FadeOutInfrontOfUnit> getFadeOutInFrontOfUnit = displayClass.getFadeOutInFrontOfUnit
		this.getFadeOutInFrontOfUnit = getFadeOutInFrontOfUnit
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.CanFadeOut> getCanFadeOut = displayClass.getCanFadeOut
		this.getFadeOutInFrontOfUnit.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getCanFadeOut.m_Cache
		this.getCanFadeOut = getCanFadeOut
		this.getCanFadeOut.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut
	System.Void WriteToDisplayClass(ProjectM.Presentation.FadeOutObstaclesSystem/<>c__DisplayClass9_0& displayClass)
		Unity.Entities.LookupCache m_Cache = this.getFadeOutInFrontOfUnit.m_Cache
		displayClass.uniqueHitsHashSet = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.FadeOutInfrontOfUnit> getFadeOutInFrontOfUnit = this.getFadeOutInFrontOfUnit
		displayClass.getFadeOutInFrontOfUnit = getFadeOutInFrontOfUnit
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.CanFadeOut> getCanFadeOut = this.getCanFadeOut
		displayClass.getFadeOutInFrontOfUnit.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getCanFadeOut.m_Cache
		displayClass.getCanFadeOut = getCanFadeOut
		displayClass.getCanFadeOut.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.FadeOutObstaclesSystem componentSystem, ProjectM.Presentation.FadeOutObstaclesSystem/<>c__DisplayClass9_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut/ProjectM.Presentation.RunWithoutJobSystem_00000189$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return



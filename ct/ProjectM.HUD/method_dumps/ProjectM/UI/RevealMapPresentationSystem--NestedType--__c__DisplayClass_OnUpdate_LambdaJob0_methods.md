Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody()
		  = this.
		System.Single single = this.localCharacterPosition.z
		  = this.
		  = this.

		Unity.Mathematics.float4 float4 = Unity.Mathematics.math.mul()
		  = this.
		  = this.
		  = this.

		Unity.Mathematics.float4 float42 = Unity.Mathematics.math.mul()
		  = this.
		  = this.
		  = this.

		Unity.Mathematics.float4 float43 = Unity.Mathematics.math.mul()
		ulong local29 = 0
		System.Int64 local30 = 256
		System.Int64 local31 = 256

		if (local29 < local30)

		    if (local29 < Math)
		        local29 += local29

		        if (constant11 <= constant19)
		            ulong local33 = 0

		            [instruction error - managed method being called is null]
		            Unity.Collections.NativeArray`1<System.Byte> revealBuffer = this.revealBuffer
		            revealBuffer.m_Buffer = local33
		        endif
                
		        local29 += 1
		        local29 += 256
		    endif
            
		    local29 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.RevealMapPresentationSystem/<>c__DisplayClass6_0& displayClass)
		System.Single single = displayClass.localCharacterPosition.z
		  = displayClass.
		this.projectionMatrix = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		Unity.Collections.NativeArray`1<System.Byte> revealBuffer = displayClass.revealBuffer
		this.localCharacterPosition.z = single
		this. = 
		this.revealBuffer = revealBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.RevealMapPresentationSystem/<>c__DisplayClass6_0& displayClass)
		System.Single single = this.localCharacterPosition.z
		  = this.
		displayClass.projectionMatrix = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		Unity.Collections.NativeArray`1<System.Byte> revealBuffer = this.revealBuffer
		displayClass.localCharacterPosition.z = single
		displayClass. = 
		displayClass.revealBuffer = revealBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute()

		this.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.RevealMapPresentationSystem componentSystem, ProjectM.UI.RevealMapPresentationSystem/<>c__DisplayClass6_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_00000F6C$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return



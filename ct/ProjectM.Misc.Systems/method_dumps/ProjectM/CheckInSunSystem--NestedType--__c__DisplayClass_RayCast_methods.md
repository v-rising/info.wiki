Type: <>c__DisplayClass_RayCast


	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_RayCast
	System.Void OriginalLambdaBody(ProjectM.TakeDamageInSun& takeDamageInSun, Unity.Transforms.Translation& translation)
		ProjectM.ModifiableBool alwaysInSun = takeDamageInSun.AlwaysInSun

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(alwaysInSun) //(ModifiableBool e)

		if (boolean == False)

		    if (takeDamageInSun.IsInSun != boolean)
		          = translation.
		          = this.

		        System.Boolean boolean2 = ProjectM.SunUtility.RaycastTo()
		        System.Boolean local11 = boolean2 == False
		        takeDamageInSun.IsInSun = local11
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_RayCast
	System.Void ReadFromDisplayClass(ProjectM.CheckInSunSystem/<>c__DisplayClass9_0& displayClass)
		  = displayClass.
		this. = 
		this.collisionWorld = 
		this.collisionWorld.Broadphase = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this.sun = 
		this.collisionWorld = 
		this.collisionWorld.Broadphase = 
		this. = 
		this. = 
		this. = 
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_RayCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_RayCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_RayCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_RayCast/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_182A811B2
        endif

		ProjectM.TakeDamageInSun takeDamageInSun = runtimes.For(local5) //(Int32 i)

		Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		this.OriginalLambdaBody(takeDamageInSun, translation) //(TakeDamageInSun& takeDamageInSun, Translation& translation)
		local5 += 1

		INSN_182A811B2:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_RayCast
	System.Void ScheduleTimeInitialize(ProjectM.CheckInSunSystem componentSystem, ProjectM.CheckInSunSystem/<>c__DisplayClass9_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CheckInSunSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)
		return



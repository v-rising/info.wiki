Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(System.Int32 entityInQueryIndex, Unity.Transforms.LocalToWorld& localToWorld, ProjectM.Audio.StudioListener& studioListener)
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.
		ulong local5 = 0

		Unity.Mathematics.float3 forward = .Forward
		ulong local7 = 0
		  = localToWorld.
		System.Single single = forward.z
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 forward2 = .Forward
		System.Single single2 = forward2.z
		  = studioListener.

		if (constant15 != 0)
		endif
        
		ulong local19 = 0
		ProjectM.Audio.StudioListenerSystem <>4__this = this.<>4__this
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = <>4__this._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		FMOD.RESULT rESULT = .setListenerAttributes(entityInQueryIndex, local7) //(Int32 listener, ATTRIBUTES_3D attributes)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Audio.StudioListenerSystem/<>c__DisplayClass3_0& displayClass)
		ProjectM.Audio.StudioListenerSystem <>4__this = displayClass.<>4__this
		this.fakeTurnOffListener = constant1
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Audio.StudioListenerSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.fakeTurnOffListener = constant1
		ProjectM.Audio.StudioListenerSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    System.Int32 int32 = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)

		    ProjectM.Audio.StudioListener studioListener = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(int32, localToWorld, studioListener) //(Int32 entityInQueryIndex, LocalToWorld& localToWorld, StudioListener& studioListener)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Audio.StudioListenerSystem componentSystem, ProjectM.Audio.StudioListenerSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(StudioListenerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.StudioListenerSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



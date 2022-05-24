Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.ZoomModifierArea& zoomModifierArea, Unity.Transforms.LocalToWorld& localToWorld)
		System.Single radius = zoomModifierArea.Radius
		ulong local4 = 0
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		if (constant5 == local4)

		    Unity.Mathematics.float3 position = .Position
		      = this.
		      = this.
		else
		    System.Single keepZoomBonusDistance = zoomModifierArea.KeepZoomBonusDistance

		    Unity.Mathematics.float3 position2 = .Position
		      = this.
		    System.Single single = position2.z
		      = this.

		    if ( > radius)
		    endif
            
		    System.Single weight = zoomModifierArea.Weight
		    ulong local11 = 0

		    if (weight <= local11)
                goto INSN_181E51859
            endif

		    if (constant7 != 0)
                goto INSN_181E51859
            endif
		    zoomModifierArea.Weight = weight
		    keepZoomBonusDistance = weight

		    INSN_181E51859:
		    keepZoomBonusDistance = weight

		    if (constant9 == 0)
                goto INSN_181E51886
            endif
		    zoomModifierArea.Weight = keepZoomBonusDistance

		    INSN_181E51886:

		    [instruction error - managed method being called is null]

		    if (single != 0)
                goto INSN_181E5189A
            endif

		    if (keepZoomBonusDistance <= 0x3F800000)
                goto INSN_181E5189E
            endif

		    INSN_181E5189A:

		    INSN_181E5189E:
		    ulong local13 = 0

		    [instruction error - managed method being called is null]

		    if (single != 0)
                goto INSN_181E518B1
            endif

		    if (local11 <= 0x3F800000)
                goto INSN_181E518B4
            endif

		    INSN_181E518B1:
		    ulong local14 = 0

		    INSN_181E518B4:
		    zoomModifierArea.Weight = local14

		    if (local14 <= local11)
                goto INSN_181E518ED
            endif
		    System.Int32 importance = zoomModifierArea.Importance

		    .Add(local13) //(T& value)

		    INSN_181E518ED:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ZoomModifierAreaSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ZoomModifier> zoomModifiers = displayClass.zoomModifiers
		this. = 
		System.Double deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		Unity.Entities.Entity localUser = displayClass.localUser
		this.localUser = localUser
		this.zoomModifiers = zoomModifiers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ZoomModifierAreaSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ZoomModifier> zoomModifiers = this.zoomModifiers
		displayClass. = 
		System.Double deltaTime = this.deltaTime
		displayClass.deltaTime = deltaTime
		Unity.Entities.Entity localUser = this.localUser
		displayClass.localUser = localUser
		displayClass.zoomModifiers = zoomModifiers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.ZoomModifierArea zoomModifierArea = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ZoomModifierAreaSystem componentSystem, ProjectM.ZoomModifierAreaSystem/<>c__DisplayClass2_0& displayClass)
		ulong local3 = 0

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000000DD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ZoomModifierAreaSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Pylonstation& pylonstation)
		System.Int32 96 = 96

		if (pylonstation.ChangedStateThisFrame != False)

		    if ( == 0)
		          = pylonstation.

		        System.Boolean isProcessing = .IsProcessing

		        if (isProcessing != False)
		            EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		            EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer

		            if (isProcessing == False)
		                ulong local15 = 0
		            else

		                if ( == 0)
		                    ProjectM.PrefabCollectionSystem prefabCollection = this.prefabCollection
		                    System.Int64 local21 = 2
		                    EntityCommandBufferSafe destroyCommandBuffer2 = this.destroyCommandBuffer

		                    if ( == 0)
		                        ProjectM.CastleBuffsSettings settings = this.settings
		                        ulong local24 = 0
		                        ulong local25 = 0
		                        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = prefabCollection._PrefabGuidToEntityMap
		                        ProjectM.PrefabGUID local27 = settings.InvulnerableBuff

		                        System.Boolean boolean = .TryGetValue(local27, local25) //(TKey key, TValue& item)

		                        if (boolean == False)
                                    goto INSN_18230605C
                                endif
		                        ProjectM.PrefabGUID local29 = settings.InvulnerableBuff

		                        System.Boolean boolean2 = ProjectM.BuffUtility.TryRemoveBuff()

		                        if (boolean2 != False)
                                    goto INSN_1823060B1
                                endif

		                        INSN_18230605C:

		                        System.String string = System.String.Format("Couldn't find {0} in CastleBuffsSettings", boolean2) //(String format, Object arg0)

		                        UnityEngine.Debug.LogWarning(string) //(Object message)

		                        INSN_1823060B1:
		                    endif
                            
		                    return
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleBuffsSystem/<>c__DisplayClass5_0& displayClass)
		ProjectM.PrefabCollectionSystem prefabCollection = displayClass.prefabCollection
		ProjectM.CastleBuffsSettings settings = displayClass.settings
		this.prefabCollection = prefabCollection
		this.settings = settings
		System.Int64 local5 = 2
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = local5
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleBuffsSystem/<>c__DisplayClass5_0& displayClass)
		ProjectM.PrefabCollectionSystem prefabCollection = this.prefabCollection
		ProjectM.CastleBuffsSettings settings = this.settings
		displayClass.prefabCollection = prefabCollection
		displayClass.settings = settings
		System.Int64 local5 = 2
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = local5
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Pylonstation pylonstation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuffsSystem componentSystem, ProjectM.CastleBuffsSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



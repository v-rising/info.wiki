Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Blood& blood)
		ulong local3 = 0
		ulong local4 = 0

		if (blood.StopDrainOnDisconnect != local3)

		    System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		    if (boolean == False)
                goto INSN_1807562B0
            endif
		endif
        

		if (this.drainBloodDisabled != local4)
            goto INSN_1807560DB
        endif
		System.UInt16 _Identifier = blood.LossPerSecond._Identifier

		[instruction error - managed method being called is null]
		Unity.Mathematics.half bloodDrainModifier = this.bloodDrainModifier
		System.UInt16 local10 = bloodDrainModifier.value
		System.Int64 local12 = 0x38000000
		local12 += local10
		  =  * .
		blood.Value = constant9

		INSN_1807560DB:
		System.UInt16 _Identifier2 = blood.MaxBlood._Identifier

		[instruction error - managed method being called is null]

		if (constant9 <= )
            goto INSN_180756128
        endif
		System.UInt16 _Identifier3 = blood.MaxBlood._Identifier

		[instruction error - managed method being called is null]
		blood.Value = 

		INSN_180756128:
		ulong local17 = 0

		if (local17 <= constant16)
            goto INSN_18075614B
        endif
		ProjectM.PrefabGUID defaultBloodType = blood.DefaultBloodType
		blood.BloodType = defaultBloodType
		blood.Value = local4
		blood.Quality = local4

		INSN_18075614B:

		if (local17 != constant16)
            goto INSN_180756251
        endif
		Unity.Entities.Entity debuffEntity = blood.DebuffEntity
		ulong local20 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (defaultBloodType == 0)
            goto INSN_180756251
        endif
		ProjectM.PrefabGUID debuffPrefab = blood.DebuffPrefab

		System.Boolean boolean2 = .TryGetValue(debuffPrefab, local4) //(TKey key, TValue& item)

		if (boolean2 == False)
            goto INSN_1807562A0
        endif
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		ulong local25 = 0
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		System.Int32 2 = 2

		System.Boolean boolean3 = ProjectM.BuffUtility.TrySpawnBuff()

		if (boolean3 == False)
            goto INSN_1807562A0
        endif

		.SetComponent<ProjectM.Blood>()

		INSN_180756251:

		if (constant30 <= local17)
            goto INSN_1807562A0
        endif
		Unity.Entities.Entity debuffEntity2 = blood.DebuffEntity
		ulong local34 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local4 == 0)
            goto INSN_1807562A0
        endif
		EntityCommandBufferSafe destroyCommandBuffer2 = this.destroyCommandBuffer
		Unity.Entities.Entity debuffEntity3 = blood.DebuffEntity
		ulong local39 = 0

		ProjectM.Shared.DestroyUtility.Destroy(destroyCommandBuffer2, debuffEntity3, local39) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		ulong local40 = 0

		[instruction error - managed method being called is null]
		blood.DebuffEntity = local4

		INSN_1807562A0:

		INSN_1807562B0:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/<>c__DisplayClass5_0& displayClass)
		System.Boolean drainBloodDisabled = displayClass.drainBloodDisabled
		this.drainBloodDisabled = drainBloodDisabled
		System.Single deltaTime = displayClass.deltaTime
		  = displayClass.
		this.deltaTime = deltaTime
		Unity.Mathematics.half bloodDrainModifier = displayClass.bloodDrainModifier
		this.getIsConnected = constant1
		this.bloodDrainModifier = bloodDrainModifier
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this. = 
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/<>c__DisplayClass5_0& displayClass)
		System.Boolean drainBloodDisabled = this.drainBloodDisabled
		displayClass.drainBloodDisabled = drainBloodDisabled
		System.Single deltaTime = this.deltaTime
		  = this.
		displayClass.deltaTime = deltaTime
		Unity.Mathematics.half bloodDrainModifier = this.bloodDrainModifier
		displayClass.getIsConnected = constant1
		displayClass.bloodDrainModifier = bloodDrainModifier
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass. = 
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Blood blood = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.BloodLossPerSecondSystem componentSystem, ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BloodLossPerSecondSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000010D6$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.BloodLossPerSecondSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



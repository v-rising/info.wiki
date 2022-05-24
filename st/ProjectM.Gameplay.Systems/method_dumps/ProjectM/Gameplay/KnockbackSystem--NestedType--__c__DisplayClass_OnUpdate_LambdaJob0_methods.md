Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Knockback& knockback, ProjectM.Buff& buff, ProjectM.Age& age, ProjectM.LifeTime& lifetime)

		if (constant9 != 0)
		endif
        

		if (knockback.ApplyStun == False)
            goto INSN_18065D0F4
        endif
		ProjectM.ModificationId canCastModId = knockback.CanCastModId

		if (constant9 != 0)
            goto INSN_18065CF91
        endif

		if (canCastModId != 0)
            goto INSN_18065D0F4
        endif

		System.Boolean boolean = this.HasComponent()

		if (boolean == False)
            goto INSN_18065D0F4
        endif
		  = boolean.
		  = boolean.
		  = boolean.
		  = boolean.
		  = boolean.
		  = boolean.
		  = boolean.
		  = boolean.
		  = boolean.
		  = boolean.

		Unity.Entities.DynamicBuffer`1<T> item = .Item
		ulong local11 = 0
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences

		ProjectM.ModificationId modificationId = .ApplyModification()
		knockback.CanCastModId = modificationId

		INSN_18065CF91:

		if (constant37 == 0)
            goto INSN_18065D0F4
        endif
		ProjectM.ModificationId canCastModId2 = knockback.CanCastModId

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		System.Int32 local23 = canCastModId2.Id

		System.Boolean boolean2 = .RemoveModification()
		ulong local26 = 0
		knockback.CanCastModId = local26

		INSN_18065D0F4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.KnockbackSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getAbilityBar_Shared = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getCanCastModification = displayClass.getCanCastModification
		this. = 
		  = displayClass.
		this.getCanCastModification = getCanCastModification
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		this.modificationStruct.ModificationReferences = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.KnockbackSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getAbilityBar_Shared = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getCanCastModification = this.getCanCastModification
		displayClass. = 
		  = this.
		displayClass.getCanCastModification = getCanCastModification
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_180657F15
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		ProjectM.Knockback knockback = .For(local5) //(Int32 i)

		ProjectM.Buff buff = .For(local5) //(Int32 i)

		ProjectM.Age age = .For(local5) //(Int32 i)

		ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)
		local5 += 1

		INSN_180657F15:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.KnockbackSystem componentSystem, ProjectM.Gameplay.KnockbackSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(KnockbackSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.RunWithoutJobSystem_00000FF8$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.KnockbackSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



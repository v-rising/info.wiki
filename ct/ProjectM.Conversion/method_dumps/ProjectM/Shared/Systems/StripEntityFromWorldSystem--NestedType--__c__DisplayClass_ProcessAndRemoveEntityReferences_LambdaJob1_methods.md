Type: <>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> linkedEntityGroup)

		System.Int32 length = linkedEntityGroup.Length

		this.Add()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> newRemovableEntities = this.newRemovableEntities
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> blockingRefCounts = this.blockingRefCounts
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> blockedByPointersToChilds = this.blockedByPointersToChilds

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    if (local8 != 0)

		        .set_Item()

		        if (local8 == 0)

		            System.Boolean boolean2 = .TryGetValue()

		            if (boolean2 != False)
		            endif
                    

		            .Add()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> linkedEntityGroupsToRemove = displayClass.linkedEntityGroupsToRemove
		this.linkedEntityGroupsToRemove = linkedEntityGroupsToRemove
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> blockedByPointersToChilds = displayClass.blockedByPointersToChilds
		this.blockedByPointersToChilds = blockedByPointersToChilds
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> blockingRefCounts = displayClass.blockingRefCounts
		this.blockingRefCounts = blockingRefCounts
		Unity.Collections.NativeList`1<Unity.Entities.Entity> newRemovableEntities = displayClass.newRemovableEntities
		this.newRemovableEntities = newRemovableEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.linkedEntityGroupsToRemove = constant1
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> blockedByPointersToChilds = this.blockedByPointersToChilds
		displayClass.blockedByPointersToChilds = blockedByPointersToChilds
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> blockingRefCounts = this.blockingRefCounts
		displayClass.blockingRefCounts = blockingRefCounts
		Unity.Collections.NativeList`1<Unity.Entities.Entity> newRemovableEntities = this.newRemovableEntities
		displayClass.newRemovableEntities = newRemovableEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.StripEntityFromWorldSystem componentSystem, ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		ulong local4 = 0

		.ScheduleTimeInitialize(componentSystem, local4) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1/ProjectM.Shared.Systems.RunWithoutJobSystem_000000AF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1 <>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1>()
		return



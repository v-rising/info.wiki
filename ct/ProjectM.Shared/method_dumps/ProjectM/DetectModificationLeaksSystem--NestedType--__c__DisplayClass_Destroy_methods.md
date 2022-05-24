Type: <>c__DisplayClass_Destroy


	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)
		ulong local2 = 0

		System.Boolean boolean = this.TryGetFirstValue()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean == False)
		        ProjectM.DetectModificationLeaksSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        ProjectM.DetectModificationLeaksSystem.FindAndFixModificationLeaks<ProjectM.BoolModificationBuffer, ProjectM.ModifiableBool, System.Boolean>()
		        ProjectM.DetectModificationLeaksSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        ProjectM.DetectModificationLeaksSystem.FindAndFixModificationLeaks<ProjectM.EntityModificationBuffer, ProjectM.ModifiableEntity, Unity.Entities.Entity>()
		        ProjectM.DetectModificationLeaksSystem <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        ProjectM.DetectModificationLeaksSystem.FindAndFixModificationLeaks<ProjectM.Float3ModificationBuffer, ProjectM.ModifiableFloat3, Unity.Mathematics.float3>()
		        ProjectM.DetectModificationLeaksSystem <>4__this4 = this.<>4__this

		        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		        ProjectM.DetectModificationLeaksSystem.FindAndFixModificationLeaks<ProjectM.FloatModificationBuffer, ProjectM.ModifiableFloat, System.Single>()
		        ProjectM.DetectModificationLeaksSystem <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		        ProjectM.DetectModificationLeaksSystem.FindAndFixModificationLeaks<ProjectM.IntModificationBuffer, ProjectM.ModifiableInt, System.Int32>()
		        ProjectM.DetectModificationLeaksSystem <>4__this6 = this.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		        ProjectM.DetectModificationLeaksSystem.FindAndFixModificationLeaks<ProjectM.NetworkedEntityModificationBuffer, ProjectM.ModifiableNetworkedEntity, ProjectM.NetworkedEntity>()
		        ProjectM.DetectModificationLeaksSystem <>4__this7 = this.<>4__this

		        Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		        ProjectM.DetectModificationLeaksSystem.FindAndFixModificationLeaks<ProjectM.PrefabGUIDModificationBuffer, ProjectM.ModifiablePrefabGUID, ProjectM.PrefabGUID>()
		    endif
            

		    System.Boolean boolean2 = this.TryGetNextValue()

		    if (boolean2 == False)

		        System.Int32 int32 = this.Remove(entity) //(TKey key)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void ReadFromDisplayClass(ProjectM.DetectModificationLeaksSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.DetectModificationLeaksSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		this.modificationSourceMappings = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void WriteToDisplayClass(ProjectM.DetectModificationLeaksSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.modificationSourceMappings = constant1
		ProjectM.DetectModificationLeaksSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		this._runtimes = local4

		this.IterateEntities(chunk, local4) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy
	System.Void ScheduleTimeInitialize(ProjectM.DetectModificationLeaksSystem componentSystem, ProjectM.DetectModificationLeaksSystem/<>c__DisplayClass2_0& displayClass)

		[instruction error - managed method being called is null]

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy <>c__DisplayClass_Destroy = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy>()
		return



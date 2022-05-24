Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.EntityAimData& aimData, ProjectM.TargetDirection& targetDirection)
		ulong local6 = 0
		  = translation.

		[instruction error - managed method being called is null]
		ulong local8 = 0
		  = local6.
		  = translation.

		[instruction error - managed method being called is null]
		  = local6.
		ulong local10 = 0

		if (constant13 != local10)

		    UnityEngine.Color green = UnityEngine.Color.green
		else

		    UnityEngine.Color red = UnityEngine.Color.red
		endif
        

		UnityEngine.Debug.DrawLine()
		  = translation.

		[instruction error - managed method being called is null]
		System.Single single = red.b
		  = translation.
		  = red.

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single2 = float3.z

		[instruction error - managed method being called is null]
		System.Single single3 = red.b
		ulong local22 = 0

		if (constant30 == local22)
            goto INSN_181C1DBA1
        endif

		UnityEngine.Color blue = UnityEngine.Color.blue

		INSN_181C1DBA1:

		UnityEngine.Color magenta = UnityEngine.Color.magenta

		UnityEngine.Debug.DrawLine()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_181C1DD72
        endif
		  = translation.

		[instruction error - managed method being called is null]
		  = boolean.
		  = translation.

		T item = .Item
		  = .
		  = .
		  = .

		Unity.Mathematics.float3 forward = .Forward
		System.Single single4 = forward.z

		[instruction error - managed method being called is null]
		  = boolean.
		ulong local36 = 0

		if (constant53 == local36)
            goto INSN_181C1DD19
        endif

		UnityEngine.Color black = UnityEngine.Color.black

		INSN_181C1DD19:

		UnityEngine.Color white = UnityEngine.Color.white

		UnityEngine.Debug.DrawLine()

		INSN_181C1DD72:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ShowAimSystem/<>c__DisplayClass2_0& displayClass)
		this.isServer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ShowAimSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.isServer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_181C1CE15
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		ProjectM.EntityAimData entityAimData = .For(local5) //(Int32 i)

		ProjectM.TargetDirection targetDirection = .For(local5) //(Int32 i)
		local5 += 1

		INSN_181C1CE15:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ShowAimSystem componentSystem, ProjectM.ShowAimSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowAimSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_LocalToWorld_0 = constant10
		this._ComponentDataFromEntity_LocalToWorld_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000017D9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ShowAimSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



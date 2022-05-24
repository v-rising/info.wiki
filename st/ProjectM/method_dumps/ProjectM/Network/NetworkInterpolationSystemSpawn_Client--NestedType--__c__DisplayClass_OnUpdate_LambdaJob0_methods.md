Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Transforms.Translation& translation, ProjectM.LastTranslation& lastTranslation, Unity.Transforms.Rotation& rotation, ProjectM.Velocity& velocity, ProjectM.EntityInput& entityInput, ProjectM.MoveVelocity& moveVelocity, ProjectM.Network.NetworkInterpolated_Client& client, ProjectM.Network.NetworkInterpolated_Shared& shared)
		. = 0
		  = translation.

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		System.Single single = float3.z
		translation. = single
		  = lastTranslation.

		Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()
		System.Single single2 = float32.z
		lastTranslation. = single2
		rotation.Value = 

		Unity.Mathematics.float3 float33 = Float2Extensions.Float3FromXz()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.NetworkInterpolationSystemSpawn_Client/<>c__DisplayClass0_0& displayClass)
		this.currentTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.NetworkInterpolationSystemSpawn_Client/<>c__DisplayClass0_0& displayClass)
		displayClass.currentTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.EntityInput> runtime_entityInput = runtimes.runtime_entityInput
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Network.NetworkInterpolated_Client> runtime_client = runtimes.runtime_client
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.Translation translation = runtimes.For(local5) //(Int32 i)

		    ProjectM.LastTranslation lastTranslation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.Velocity velocity = .For(local5) //(Int32 i)

		    ProjectM.EntityInput entityInput = .For(local5) //(Int32 i)

		    ProjectM.MoveVelocity moveVelocity = .For(local5) //(Int32 i)

		    ProjectM.Network.NetworkInterpolated_Client networkInterpolated_Client = .For(local5) //(Int32 i)

		    ProjectM.Network.NetworkInterpolated_Shared networkInterpolated_Shared = .For(local5) //(Int32 i)

		    .OriginalLambdaBody(translation, lastTranslation, rotation, velocity, entityInput, moveVelocity, networkInterpolated_Client, networkInterpolated_Shared) //(Translation& translation, LastTranslation& lastTranslation, Rotation& rotation, Velocity& velocity, EntityInput& entityInput, MoveVelocity& moveVelocity, NetworkInterpolated_Client& client, NetworkInterpolated_Shared& shared)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.NetworkInterpolationSystemSpawn_Client componentSystem, ProjectM.Network.NetworkInterpolationSystemSpawn_Client/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(NetworkInterpolationSystemSpawn_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Network.RunWithoutJobSystem_00002A23$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.NetworkInterpolationSystemSpawn_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



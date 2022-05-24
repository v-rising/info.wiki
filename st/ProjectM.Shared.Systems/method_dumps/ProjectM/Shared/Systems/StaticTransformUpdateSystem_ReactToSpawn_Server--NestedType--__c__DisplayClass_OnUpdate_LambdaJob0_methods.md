Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.StaticTransformCompatible& staticTransformCompatible, ProjectM.PrefabGUID& prefabGuid, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local10 = 0

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()
		Unity.Mathematics.float4 float4 = float4x4.c2
		Unity.Mathematics.float4 float42 = float4x4.c3

		ProjectM.Tiles.TileRotation tileRotation = ProjectM.Tiles.TileUtility.GetTileRotation()

		if (constant13 != local10)
		else
		endif
        
		staticTransformCompatible.NonStaticTransform_Pos = float4
		staticTransformCompatible.NonStaticTransform_Pos.y = float42
		if (constant13 == local10) System.Byte local17 = tileRotation.value__
		staticTransformCompatible.NonStaticTransform_Rotation = local17

		if (constant13 == local10)
            goto INSN_181E84030
        endif
		ulong local18 = 0

		INSN_181E84030:
		staticTransformCompatible.NonStaticTransform_Height = local18
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.PrefabGUID> runtime_prefabGuid = runtimes.runtime_prefabGuid
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.StaticTransformCompatible staticTransformCompatible = .For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(StaticTransformUpdateSystem_ReactToSpawn_Server componentSystem)
		return



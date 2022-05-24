Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StaticTransformUpdateSystem_Update_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.StaticTransformCompatible& staticTransformCompatible, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)

		ProjectM.Tiles.TileRotation tileRotationFromQuaternion = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()
		ulong local7 = 0

		if (constant3 != local7)
		else
		      = translation.
		endif
        
		staticTransformCompatible.NonStaticTransform_Pos = 0
		staticTransformCompatible.NonStaticTransform_Pos.y = 0
		if (constant3 == local7) System.Byte local8 = tileRotationFromQuaternion.value__
		staticTransformCompatible.NonStaticTransform_Rotation = local8

		if (constant3 == local7)
            goto INSN_181A83ED3
        endif
		ulong local9 = 0
		staticTransformCompatible.NonStaticTransform_Height = local9
		return

		INSN_181A83ED3:
		  = translation.
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StaticTransformUpdateSystem_Update_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.StaticTransformUpdateSystem_Update_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StaticTransformUpdateSystem_Update_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.StaticTransformUpdateSystem_Update_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.StaticTransformCompatible staticTransformCompatible = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(staticTransformCompatible, translation, rotation) //(StaticTransformCompatible& staticTransformCompatible, Translation& translation, Rotation& rotation)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StaticTransformUpdateSystem_Update_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.StaticTransformUpdateSystem_Update_Server componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(StaticTransformUpdateSystem_Update_Server componentSystem)
		return



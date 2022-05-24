Type: CalculateChangesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem/CalculateChangesJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> localToWorldHandle = this.LocalToWorldHandle
		ulong local5 = 0

		System.Boolean boolean = chunk.DidChange<Unity.Transforms.LocalToWorld>()

		if (boolean != False)

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> localToWorldHandle2 = this.LocalToWorldHandle

		    Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray2 = .GetNativeArray<Unity.Transforms.LocalToWorld>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.TilePosition> tilePositionHandle = this.TilePositionHandle

		    Unity.Collections.NativeArray`1<ProjectM.TilePosition> nativeArray3 = .GetNativeArray<ProjectM.TilePosition>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.TileData> tileDataHandle = this.TileDataHandle

		    Unity.Collections.NativeArray`1<ProjectM.TileData> nativeArray4 = .GetNativeArray<ProjectM.TileData>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.TileBounds> tileBoundsHandle = this.TileBoundsHandle

		    Unity.Collections.NativeArray`1<ProjectM.TileBounds> nativeArray5 = .GetNativeArray<ProjectM.TileBounds>()
		    Unity.Entities.SharedComponentTypeHandle`1<ProjectM.TileModelRegistrationState> tileModelRegistrationStateHandle = this.TileModelRegistrationStateHandle

		    System.Int32 sharedComponentIndex = chunk.GetSharedComponentIndex<ProjectM.TileModelRegistrationState>(tileModelRegistrationStateHandle) //(SharedComponentTypeHandle`1 chunkSharedComponentData)
		    System.Boolean local23 = sharedComponentIndex == this.RegisteredSharedComponentIndex
		    ulong local25 = 0

		    System.Int32 count = chunk.Count

		    if (count > 0)
		        count -= 

		        ProjectM.TileBlob value = .Value
		        System.Single single = value.PivotSettings.CustomPivotPoint.y

		        ProjectM.TilePosition tilePosition = ProjectM.TilePosition.GetTilePosition()
		        ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation
		          = .

		        System.Boolean boolean2 = .Equals()

		        if (boolean2 == False)

		            ProjectM.TileBlob value2 = .Value
		            ProjectM.TileType tileTypes = value2.TileTypes

		            ProjectM.TileBlob value3 = .Value

		            ProjectM.BoundsMinMax boundsMinMax = .Rotate()
		            ulong local42 = 0

		            ProjectM.BoundsMinMax boundsMinMax2 = .Offset()
		            local42 += 32

		            if (constant49 != 0)

		                local42.Enqueue()
		            endif
                    
		            local21. = constant48

		            if (tileTypes == constant53)
                        goto INSN_181E7BD3C
                    endif

		            local42.Enqueue()

		            INSN_181E7BD3C:
		            local42 += 8

		            local42.Enqueue()
		        endif
                
		        local25 += 1
		         += 8

		        System.Int32 count2 = .Count
		    endif
            
		endif
        
		return



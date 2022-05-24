Type: UpdateSurfaceTypesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTypeUpdateSystem/UpdateSurfaceTypesJob
	System.Void Execute()
		ulong local1 = 0
		ulong local3 = 0

		if ( > local1)
		    ulong local5 = 0

		    System.Boolean boolean = this.TryGetCoreChunk()

		    if (boolean != False)

		        ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()
		        ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		        System.Boolean boolean2 = this.TryGetChunk()

		        if (boolean2 == False)
		        else

		            System.Boolean boolean3 = .HasComponent()

		            if (boolean3 == False)
		            else

		                System.Boolean boolean4 = .HasComponent()
		            endif
                    

		            Unity.Entities.DynamicBuffer`1<T> item = .Item

		            Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		            Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		            if (boolean2 == False)
                        goto INSN_1810930CF
                    endif

		            if (boolean4 == False)
                        goto INSN_1810930CF
                    endif

		            Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		            Unity.Entities.DynamicBuffer`1<T> item5 = .Item
		            ulong local28 = 0

		            ProjectM.Terrain.SurfaceControlColors item6 = .Item
		            UnityEngine.Color32 local31 = item6.Color

		            ProjectM.Terrain.SurfaceControlIndexes item7 = .Item

		            System.Boolean isAdditive = .IsAdditive()

		            if (isAdditive == False)
                        goto INSN_18109304E
                    endif

		            INSN_18109304E:

		            ProjectM.Terrain.SurfaceControlColors item8 = .Item
		            UnityEngine.Color32 local36 = item8.Color

		            ProjectM.Terrain.SurfaceControlIndexes item9 = .Item
		            System.Int32 local39 = local36.rgba

		            System.Byte dominantChannel = ProjectM.Terrain.SurfaceUtilities.GetDominantChannel()

		            ProjectM.Terrain.SurfaceIndex surfaceIndex = local39.GetSurfaceIndex(dominantChannel) //(Byte channelIndex)

		            [instruction error - managed method being called is null]

		            .set_Item(local28, surfaceIndex) //(Int32 index, T value)
		            local28 += 1

		            if (isAdditive != False)
                        goto INSN_181093010
                    endif

		            INSN_1810930CF:
		            ulong local44 = 0

		            ProjectM.Terrain.SurfaceControlColors item10 = .Item
		            UnityEngine.Color32 local47 = item10.Color

		            ProjectM.Terrain.SurfaceControlIndexes item11 = .Item
		            System.Int32 local50 = local47.rgba

		            System.Byte dominantChannel2 = ProjectM.Terrain.SurfaceUtilities.GetDominantChannel()

		            ProjectM.Terrain.SurfaceIndex surfaceIndex2 = local50.GetSurfaceIndex(dominantChannel2) //(Byte channelIndex)

		            [instruction error - managed method being called is null]

		            .set_Item(local44, surfaceIndex2) //(Int32 index, T value)
		            local44 += 1

		            if (local28 != 0x19000)
                        goto INSN_1810930E0
                    endif
		        endif
                
		        local3 += 1
		        local5 += 8
		    endif
            
		    return



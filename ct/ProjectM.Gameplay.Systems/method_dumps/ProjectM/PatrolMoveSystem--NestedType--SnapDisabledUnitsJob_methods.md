Type: SnapDisabledUnitsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/SnapDisabledUnitsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		System.Boolean boolean = this.ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Follower> followerType = this.FollowerType

		    Unity.Collections.NativeArray`1<ProjectM.Follower> nativeArray = .GetNativeArray<ProjectM.Follower>()
		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Rotation> rotationType = this.RotationType

		    Unity.Collections.NativeArray`1<Unity.Transforms.Rotation> nativeArray2 = .GetNativeArray<Unity.Transforms.Rotation>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.PrefabGUID> prefabGUIDType = this.PrefabGUIDType

		    Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> nativeArray3 = .GetNativeArray<ProjectM.PrefabGUID>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.LastTranslation> lastTranslationType = this.LastTranslationType

		    Unity.Collections.NativeArray`1<ProjectM.LastTranslation> nativeArray4 = .GetNativeArray<ProjectM.LastTranslation>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.SpawnTransform> spawnTransformType = this.SpawnTransformType

		    Unity.Collections.NativeArray`1<ProjectM.SpawnTransform> nativeArray5 = .GetNativeArray<ProjectM.SpawnTransform>()

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray6 = .GetNativeArray()

		    if (nativeArray6 > 0)
		          = .
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        if (nativeArray6 == 1)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean2 = .HasComponent()

		            if (boolean2 != False)
		                 += 1760

		                System.Boolean boolean3 = .TryGetValue(nativeArray6, local4) //(TKey key, TValue& item)

		                if (boolean3 != False)

		                    [instruction error - managed method being called is null]

		                    T item = .Item
		                      = .

		                    System.Boolean boolean4 = ProjectM.PatrolMoveSystem.CheckPlacement()

		                    if (boolean4 != False)

		                        T item2 = .Item

		                        .set_Item()
		                          = .
		                        local20. = constant52
		                        local20. = local30
		                    endif
                            
		                endif
                        
		                chunkIndex += 8
		                 += 16
		                 += 4
		                 += 12

		                if (boolean4 == False)
		                endif
                        
		                return



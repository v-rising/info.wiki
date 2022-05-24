Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelCreateNetworkedChildrenDataConversionSystem/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelCreateNetworkedChildrenDataConversionSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(ProjectM.Tiles.TileModelComponent tileModelComponent, ProjectM.Network.NetworkedComponent networkedComponent, ProjectM.PrefabGuidComponent prefabGuid)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		UnityEngine.Transform transform = networkedComponent.transform

		UnityEngine.Transform parent = transform.parent
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local11) //(Object x, Object y)

		if (boolean == False)
		    System.Collections.Generic.List`1<ProjectM.Network.NetworkedComponent> networkedChildren = this.networkedChildren

		    networkedChildren.Clear()
		    System.Collections.Generic.List`1<ProjectM.Network.NetworkedComponent> networkedChildren2 = this.networkedChildren

		    networkedComponent.GetComponentsInChildren<ProjectM.Network.NetworkedComponent>(networkedChildren2) //(List`1 results)
		    System.Collections.Generic.List`1<ProjectM.Network.NetworkedComponent> networkedChildren3 = this.networkedChildren
		    ulong local16 = 0

		    networkedChildren3.RemoveAt(local16) //(Int32 index)
		    System.Collections.Generic.List`1<ProjectM.Network.NetworkedComponent> networkedChildren4 = this.networkedChildren

		    if ( != local5)
		        System.Collections.Generic.List`1<ProjectM.Tiles.NetworkedPrefabData> list = new System.Collections.Generic.List`1<ProjectM.Tiles.NetworkedPrefabData>()

		        list..ctor()
		        System.Collections.Generic.List`1<ProjectM.Network.NetworkedComponent> networkedChildren5 = this.networkedChildren

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 != False)

		            UnityEngine.Transform transform2 = local4.transform

		            UnityEngine.Vector3 position = .position
		            System.Single single = position.z

		            UnityEngine.Transform transform3 = tileModelComponent.transform

		            UnityEngine.Vector3 position2 = .position
		            System.Single single2 = position2.z

		            UnityEngine.Transform transform4 = local4.transform

		            UnityEngine.Quaternion rotation = .rotation

		            ProjectM.PrefabGuidComponent component = local4.GetComponent<ProjectM.PrefabGuidComponent>()

		            System.Int32 count = component.Count

		            [instruction error - managed method being called is null]
		              = single.

		            [instruction error - managed method being called is null]

		            list.Add()
		        endif
                
		        local5 += 1
		        ulong local47 = 0

		        .Dispose()

		        if (constant82 != 0)
                    goto INSN_1847CA8C4
                endif

		        if (local5 == 0)
                    goto INSN_1847CA515
                endif
		        System.Int32 -1 = 4294967295

		        INSN_1847CA515:
		        System.Int32 3 = 3

		        ..ctor(3, 0x10000) //(Allocator allocator, Int32 chunkSize)

		        ProjectM.Tiles.NetworkedPrefabChildrenData networkedPrefabChildrenData = .ConstructRoot<ProjectM.Tiles.NetworkedPrefabChildrenData>()

		        Unity.Entities.BlobBuilderArray`1<ProjectM.Tiles.NetworkedPrefabData> blobBuilderArray = .Allocate<ProjectM.Tiles.NetworkedPrefabData>()

		        while (local47 < )

		            ProjectM.Tiles.NetworkedPrefabData item = .Item
		            ulong local56 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            local47 += 1
		            T[] _items = list._items
		             local58 = _items[local47]
		             local59 = _items[local47]
		            item.PrefabGUID = local58
		            item.RotationOffset = local59
		            local47 += 1
		        endwhile
                
		        networkedPrefabChildrenData.OnlySpawnChildren = _items

		        Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.NetworkedPrefabChildrenData> blobAssetReference = .CreateBlobAssetReference<ProjectM.Tiles.NetworkedPrefabChildrenData>(4) //(Allocator allocator)

		        Unity.Entities.Entity primaryEntity = .GetPrimaryEntity()

		        Unity.Entities.EntityManager dstEntityManager = .DstEntityManager

		        System.Boolean boolean3 = .AddComponentData<ProjectM.Tiles.NetworkedPrefabChildren>()
		        local48 += 1

		        .Dispose()

		        if (networkedPrefabChildrenData != 0)
                    goto INSN_1847CA8E4
                endif

		        if (local48 == 0)
                    goto INSN_1847CA6BC
                endif
		        System.Int32 local68 = local48 - 1

		        INSN_1847CA6BC:
		        System.Collections.Generic.List`1<Unity.Entities.Entity> list2 = new System.Collections.Generic.List`1<Unity.Entities.Entity>()

		        list2..ctor()

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean4 = .MoveNext()

		        if (boolean4 == False)
                    goto INSN_1847CA75D
                endif

		        UnityEngine.Transform transform5 = local4.transform

		        primaryEntity.GetEntitiesRecursively(transform5, list2) //(Transform transform, List`1 result)

		        INSN_1847CA75D:
		        local68 += 1

		        .Dispose()

		        if (networkedPrefabChildrenData != 0)
                    goto INSN_1847CA8FA
                endif

		        if (local68 == 0)
                    goto INSN_1847CA7BC
                endif
		        System.Int32 local77 = local68 - 1
		        local68 = local77
		        if ( == 474) local68 = local77

		        INSN_1847CA7BC:

		        System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		        System.Boolean boolean5 = .MoveNext()

		        if (boolean5 == False)
                    goto INSN_1847CA852
                endif

		        Unity.Entities.EntityManager dstEntityManager2 = .DstEntityManager
		        ulong local83 = 0

		        System.Boolean boolean6 = .AddComponentData<ProjectM.Tiles.NetworkChildToDestroy>(local4, local83) //(Entity entity, T componentData)

		        INSN_1847CA852:

		        .Dispose()

		        if (networkedPrefabChildrenData != 0)
                    goto INSN_1847CA90B
                endif
		    endif
            
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1847CA8C4:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1847CA8E4:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1847CA8FA:
		    throw new System.NullReferenceException()

		    INSN_1847CA90B:



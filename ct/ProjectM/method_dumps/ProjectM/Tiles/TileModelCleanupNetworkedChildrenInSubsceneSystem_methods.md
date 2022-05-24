Type: TileModelCleanupNetworkedChildrenInSubsceneSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelCleanupNetworkedChildrenInSubsceneSystem
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'NetworkChildToDestroy' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local2[0] = componentType
		System.Int32 1 = 1

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(1, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_182C3072F
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._ChildNetworkedTileModelsToDestroy = constant29
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'NetworkedPrefabChildren' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local11[0] = componentType2
		System.Int32 1 = 1

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(1, local11) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_182C306D1
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_182C3075F
        endif

		INSN_182C306D1:
		local10[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._TileModelsWithNetworkedChildren = constant46
		return
		throw new System.NullReferenceException()

		INSN_182C3072F:

		INSN_182C3075F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelCleanupNetworkedChildrenInSubsceneSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if (local2 < )

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = .HasComponent<Unity.Entities.LinkedEntityGroup>()

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		        System.Int32 length = .Length

		        if (local2 < length)

		            Unity.Entities.LinkedEntityGroup item = .Item

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean2 = .HasComponent<ProjectM.Tiles.NetworkChildToDestroy>()

		            if (boolean2 != False)

		                .RemoveAt(local2) //(Int32 index)
		            endif
                    
		            local2 += 1
		        endif
                

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.StaticHierarchyBuffer>()

		        if (boolean3 == False)
                    goto INSN_182C30A72
                endif

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.StaticHierarchyBuffer> buffer2 = .GetBuffer<ProjectM.StaticHierarchyBuffer>()

		        System.Int32 length2 = .Length

		        if (local2 >= length2)
                    goto INSN_182C30A72
                endif

		        T item2 = .Item

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        System.Boolean boolean4 = .HasComponent<ProjectM.Tiles.NetworkChildToDestroy>()

		        if (boolean4 == False)
                    goto INSN_182C30A6E
                endif

		        .RemoveAt(local2) //(Int32 index)

		        INSN_182C30A6E:
		        local2 += 1

		        INSN_182C30A72:
		        local2 += 1
		    endif
            

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager
		    Unity.Entities.EntityQuery _ChildNetworkedTileModelsToDestroy = this._ChildNetworkedTileModelsToDestroy

		    .DestroyEntity(_ChildNetworkedTileModelsToDestroy) //(EntityQuery entityQuery)
		    throw new System.MissingMethodException()

		    if (local34 != 0)
                goto INSN_182C30AEC
            endif
		    return

		    INSN_182C30AEC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelCleanupNetworkedChildrenInSubsceneSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelCleanupNetworkedChildrenInSubsceneSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



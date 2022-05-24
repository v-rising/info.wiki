Type: StoreSubSceneEntityConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.StoreSubSceneEntityConversionSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		System.Boolean boolean = UnsafeEntityManagerUtility.ComponentExistsInWorld<ProjectM.PersistenceV2/StoreSubSceneEntity>(dstEntityManager) //(EntityManager entityManager)

		if (boolean != False)

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager
		    System.Int32 1 = 1
		    Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[0]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/StoreSubSceneEntity>()
		    local11[0] = componentType

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		    ulong local19 = 0

		    System.DateTime now = System.DateTime.Now
		    System.Collections.Generic.HashSet`1<System.Type> hashSet = new System.Collections.Generic.HashSet`1<System.Type>()

		    hashSet..ctor()
		    ulong local22 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator allocator)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    .GetAllArchetypes(local22) //(NativeList`1 allArchetypes)

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        Unity.Entities.EntityArchetype current = .Current
		        System.Int32 3 = 3

		        Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 != False)

		            Unity.Entities.ComponentType current2 = .Current

		            System.Type managedType = .GetManagedType()
		            ulong local40 = 0

		            System.Boolean boolean4 = System.Type.op_Inequality(managedType, local40) //(Type left, Type right)

		            if (boolean4 != False)

		                System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Object' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                System.Boolean isAssignableFrom = typeFromHandle.IsAssignableFrom(managedType) //(Type c)

		                if (isAssignableFrom != False)

		                    System.Boolean boolean5 = hashSet.Add(managedType) //(T item)
		                endif
                        
		                local5 += 1

		                .Dispose()

		                if (local4 != 0)
                            goto INSN_182C16826
                        endif

		                if (local5 == 0)
                            goto INSN_182C15C55
                        endif
		                System.Int32 -1 = 4294967295

		                if ( != 230)
                            goto INSN_182C15C55
                        endif

		                INSN_182C15C55:
		                throw new System.MissingMethodException()

		                if (local4 != 0)
                            goto INSN_182C16831
                        endif

		                if (local5 != 0)
		                    System.Int32 -1 = 4294967295

		                    if ( == 230)
		                    endif
                            
		                    local5 += 1

		                    .Dispose()

		                    if (local4 != 0)
                                goto INSN_182C1683C
                            endif

		                    if (local5 == 0)
                                goto INSN_182C15D30
                            endif
		                    System.Int32 -1 = 4294967295

		                    INSN_182C15D30:
		                    System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Object> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Object>()

		                    dictionary..ctor()

		                    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator3 = .GetEnumerator()

		                    System.Boolean boolean6 = .MoveNext()

		                    if (boolean6 == False)
                                goto INSN_182C16137
                            endif

		                    Unity.Entities.EntityManager entityManager2 = .EntityManager
		                    Unity.Entities.ComponentType[] local57 = new Unity.Entities.ComponentType[1]

		                    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(local2) //(Type type)
		                    local57[0] = componentType2

		                    Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()
		                    System.Int32 3 = 3

		                    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()
		                    ulong local66 = 0

		                    if (local66 >= )
                                goto INSN_182C16088
                            endif

		                    Unity.Entities.EntityManager entityManager3 = .EntityManager

		                    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(local2) //(Type type)

		                    UnityEngine.Object componentObject = .GetComponentObject<UnityEngine.Object>()

		                    if (componentObject != 0)
                                goto INSN_182C15F13
                            endif

		                    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		                      = entities.
		                      = entities.

		                    INSN_182C15F13:

		                    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities2 = .GetEntities()
		                      = entities2.
		                      = entities2.

		                    if (entities2 != 0)
		                        throw new System.NullReferenceException()
		                    endwhile
                            
		                    goto INSN_182C1685C
                            
		                    local50 += 1

		                    if (entities2 == 0)
                                goto INSN_182C1602E
                            endif

		                    INSN_182C1602E:

		                    if (local4 != 0)
                                goto INSN_182C16862
                            endif

		                    if (local50 == 0)
                                goto INSN_182C16058
                            endif
		                    System.Int32 local85 = local50 - 1

		                    INSN_182C16058:
		                    local66 += 1

		                    INSN_182C16088:
		                    local85 += 1
		                    throw new System.MissingMethodException()

		                    if (local4 != 0)
                                goto INSN_182C16872
                            endif

		                    if (local85 == 0)
                                goto INSN_182C160D0
                            endif
		                    System.Int32 local88 = local85 - 1

		                    if ( != 528)
                                goto INSN_182C160D0
                            endif

		                    INSN_182C160D0:

		                    .Dispose()

		                    if (local4 != 0)
                                goto INSN_182C1687D
                            endif

		                    if (local85 != 0)
		                        System.Int32 local90 = local85 - 1
		                        local88 = local90

		                        if ( == 528)
		                            local85 = local90

		                            INSN_182C16137:
		                            local88 = local85
		                            local90 += 1

		                            .Dispose()

		                            if (local4 != 0)
                                        goto INSN_182C1688D
                                    endif

		                            if (local90 == 0)
                                        goto INSN_182C161B2
                                    endif
		                            System.Int32 local92 = local90 - 1
		                            local88 = local92
		                            if ( == 556) local90 = local92

		                            INSN_182C161B2:
		                            ulong local93 = 0

		                            if (local93 >= )
                                        goto INSN_182C1668B
                                    endif

		                            System.Boolean boolean7 = dictionary.TryGetValue()

		                            if (boolean7 == False)
                                        goto INSN_182C168D1
                                    endif

		                            if (boolean7 != False)
                                        goto INSN_182C16295
                                    endif

		                            if (local2 == 0)
                                        goto INSN_182C1627F
                                    endif

		                            if (local2 == 0)
                                        goto INSN_182C1627F
                                    endif

		                            System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Component' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                            UnityEngine.Component[] componentsInChildren = local2.GetComponentsInChildren(typeFromHandle2, True) //(Type type, Boolean includeInactive)

		                            INSN_182C1627F:

		                            System.Collections.Generic.IEnumerable`1<UnityEngine.Object> iEnumerable = System.Linq.Enumerable.Repeat<UnityEngine.Object>()

		                            INSN_182C16295:

		                            UnityEngine.GameObject gameObject = iEnumerable.gameObject

		                            System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Component' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                            UnityEngine.Component[] componentsInChildren2 = gameObject.GetComponentsInChildren(typeFromHandle3, True) //(Type type, Boolean includeInactive)

		                            if (componentsInChildren2 == 0)
                                        goto INSN_182C165F6
                                    endif

		                            if (componentsInChildren2 == 0)

		                                Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities3 = .GetEntities()
		                                  = entities3.
		                                  = entities3.
		                            else

		                                Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities4 = .GetEntities()
		                                  = entities4.
		                                  = entities4.
		                            endif
                                    

		                            if (entities4 == 0)
                                        goto INSN_182C16557
                                    endif

		                            Unity.Entities.EntityManager dstEntityManager3 = .DstEntityManager

		                            System.Boolean boolean8 = .HasComponent<ProjectM.DestroyedDuringConversion>()

		                            if (boolean8 == False)
		                            endwhile
                                    
		                            goto INSN_182C168A2
                                    

		                            Unity.Entities.EntityManager dstEntityManager4 = .DstEntityManager

		                            System.Boolean boolean9 = .HasComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>()

		                            if (boolean9 == False)

		                                Unity.Entities.EntityManager dstEntityManager5 = .DstEntityManager

		                                System.Boolean boolean10 = .AddComponent<ProjectM.PersistenceV2/MissingStoreSubSceneEntity>()

		                                System.String name = componentsInChildren2.name

		                                Unity.Entities.EntityManager dstEntityManager6 = .DstEntityManager

		                                Unity.Entities.EntityManager/EntityManagerDebug debug = .Debug

		                                System.String entityInfo = debug.GetEntityInfo()

		                                System.String string = System.String.Concat("Missing PersistenceV2.StoreSubSceneEntity on child entity of ", name, ". Entity info: ", entityInfo) //(String str0, String str1, String str2, String str3)

		                                UnityEngine.Debug.LogError(string) //(Object message)

		                                INSN_182C16557:
		                                local90 += 1

		                                if (entities4 == 0)
                                            goto INSN_182C165C3
                                        endif

		                                INSN_182C165C3:

		                                if (local4 != 0)
                                            goto INSN_182C168A8
                                        endif

		                                if (local90 != 0)
		                                endwhile
                                        
		                                goto INSN_182C168B7
                                        
		                                System.Int32 local142 = local90 - 1

		                                if ( == 927)
		                                    local90 = local142

		                                    INSN_182C165F6:
		                                    local142 = local90
		                                    local142 += 1

		                                    if (componentsInChildren2 == 0)
                                                goto INSN_182C16652
                                            endif

		                                    INSN_182C16652:

		                                    if (local4 != 0)
                                                goto INSN_182C168BD
                                            endif

		                                    if (local142 == 0)
                                                goto INSN_182C16678
                                            endif
		                                    System.Int32 local145 = local142 - 1
		                                    if ( == 953) local142 = local145

		                                    INSN_182C16678:
		                                    local93 += 1

		                                    INSN_182C1668B:
		                                    ulong local146 = 0

		                                    System.DateTime now2 = System.DateTime.Now

		                                    System.TimeSpan timeSpan = System.DateTime.op_Subtraction(now2, now) //(DateTime d1, DateTime d2)

		                                    System.Double totalMilliseconds = .TotalMilliseconds

		                                    System.String string2 = .ToString("N2") //(String format)

		                                    System.String string3 = System.String.Concat("MissingSubSceneTag analysis took ", string2, "ms") //(String str0, String str1, String str2)

		                                    UnityEngine.Debug.Log(string3) //(Object message)
		                                    local142 += 1

		                                    .Dispose()

		                                    if (local4 != 0)
                                                goto INSN_182C1696C
                                            endif

		                                    if (local142 == 0)
                                                goto INSN_182C16794
                                            endif
		                                    System.Int32 local158 = local142 - 1

		                                    if ( != 0x42F)
                                                goto INSN_182C16794
                                            endif

		                                    INSN_182C16794:
		                                    throw new System.MissingMethodException()

		                                    if (local4 != 0)
                                                goto INSN_182C16977
                                            endif

		                                    if (local142 == 0)
                                                goto INSN_182C167D5
                                            endif
		                                    System.Int32 local160 = local142 - 1

		                                    if ( != 0x42F)
                                                goto INSN_182C167D5
                                            endif

		                                    INSN_182C167D5:

		                                    .Dispose()

		                                    if (local4 != 0)
                                                goto INSN_182C16982
                                            endif
		                                endif
                                        
		                                return
		                                throw new System.IndexOutOfRangeException()
		                                throw new System.NullReferenceException()
		                                throw new System.NullReferenceException()

		                                INSN_182C16826:

		                                INSN_182C16831:

		                                INSN_182C1683C:
		                                throw new System.IndexOutOfRangeException()
		                                throw new System.NullReferenceException()

		                                INSN_182C1685C:
		                                throw new System.NullReferenceException()

		                                INSN_182C16862:
		                                throw new System.NullReferenceException()

		                                INSN_182C16872:

		                                INSN_182C1687D:
		                                throw new System.NullReferenceException()

		                                INSN_182C1688D:
		                                throw new System.NullReferenceException()
		                                throw new System.NullReferenceException()

		                                INSN_182C168A2:
		                                throw new System.NullReferenceException()

		                                INSN_182C168A8:
		                                throw new System.NullReferenceException()

		                                INSN_182C168B7:

		                                INSN_182C168D1:

		                                Unity.Entities.EntityManager dstEntityManager7 = base.DstEntityManager
		                                ulong local186 = 0

		                                Unity.Entities.EntityManager/EntityManagerDebug debug2 = .Debug
		                                throw new System.NullReferenceException()

		                                System.String entityInfo2 = debug2.GetEntityInfo(local186) //(Entity entity)

		                                System.String string4 = System.String.Concat("StoreSubSceneEntityConversionSystem - Could not find original UnityObject for converted entity ", entityInfo2) //(String str0, String str1)
		                                System.Exception exception = new System.Exception()

		                                exception..ctor(string4) //(String message)
		                                throw new System.NullReferenceException()
		                                throw new System.NullReferenceException()

		                                INSN_182C1696C:

		                                INSN_182C16977:

		                                INSN_182C16982:



	Generated Pseudocode:

	Declaring Type: ProjectM.StoreSubSceneEntityConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StoreSubSceneEntityConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



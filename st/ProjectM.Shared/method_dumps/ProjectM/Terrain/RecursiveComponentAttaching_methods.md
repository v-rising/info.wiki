Type: RecursiveComponentAttaching


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RecursiveComponentAttaching
	static System.Void AttachRecursiveComponent(GameObjectConversionSystem conversionSystem, UnityEngine.Transform transform, TComp valueToAttach)
		ulong local4 = 0
		ulong local5 = 0
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local7) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.GameObject gameObject = transform.gameObject

		    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		      = entities.
		      = entities.

		    if (local5 < )
		        local5 += local5

		        if (constant22 == IEnumerable`1)
                    goto INSN_180556C46
                endif
		        local5 += 1
		    endif
            
		      = entities.

		    if (entities == 0)
                goto INSN_180556C8D
            endif

		    Unity.Entities.EntityManager dstEntityManager = conversionSystem.DstEntityManager

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_180556C60
            endif
		      = local5.

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle(local5) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		    [instruction error - managed method being called is null]

		    if (componentType == 0)
		    endwhile
            
		    goto INSN_180556E02
            

		    Unity.Entities.EntityManager dstEntityManager2 = conversionSystem.DstEntityManager
		      = dstEntityManager2.

		    [instruction error - managed method being called is null]

		    INSN_180556C46:
		    entities += entities
		    dstEntityManager2 += MultiListEnumerator`1

		    INSN_180556C60:

		    Unity.Entities.EntityManager dstEntityManager3 = conversionSystem.DstEntityManager
		      = dstEntityManager3.

		    [instruction error - managed method being called is null]

		    INSN_180556C8D:
		    local5 += 1

		    if (entities == 0)
                goto INSN_180556CEF
            endif

		    INSN_180556CEF:

		    if (local5 != 0)
                goto INSN_180556E08
            endif

		    if (local5 == 0)
                goto INSN_180556D10
            endif
		    System.Int32 -1 = 4294967295

		    INSN_180556D10:

		    System.Collections.IEnumerator enumerator = .GetEnumerator()

		    if (enumerator != 0)

		        if (enumerator == 0)
		        else

		            if (enumerator == 0)
                        goto INSN_180556E13
                    endif
		        endif
                
		          = enumerator.
		    endwhile
            
		    goto INSN_180556E1E
            

		    if (-1 == 0)
                goto INSN_180556DEA
            endif

		    INSN_180556DEA:

		    if (local5 != 0)
                goto INSN_180556E24
            endif
		endif
        
		return

		INSN_180556E02:
		throw new System.NullReferenceException()

		INSN_180556E08:

		INSN_180556E13:

		INSN_180556E1E:
		throw new System.NullReferenceException()

		INSN_180556E24:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RecursiveComponentAttaching
	static System.Void AttachRecursiveSharedComponent(GameObjectConversionSystem conversionSystem, UnityEngine.Transform transform, TComp valueToAttach)
		ulong local4 = 0
		ulong local5 = 0
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local7) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.GameObject gameObject = transform.gameObject

		    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		      = entities.
		      = entities.

		    if (local5 < )
		        local5 += local5

		        if (constant21 == IEnumerable`1)
                    goto INSN_1805570E8
                endif
		        local5 += 1
		    endif
            
		      = entities.

		    if (entities == 0)
                goto INSN_180557143
            endif

		    if (local5 < local18)
		        local5 += local5

		        if (local5 == local18)
                    goto INSN_180557102
                endif
		        local5 += 1
		    endif
            
		      = entities.

		    Unity.Entities.EntityManager dstEntityManager = conversionSystem.DstEntityManager

		    System.Boolean boolean2 = .HasComponent()

		    Unity.Entities.EntityManager dstEntityManager2 = conversionSystem.DstEntityManager
		      = dstEntityManager2.

		    [instruction error - managed method being called is null]
		endwhile
        
		goto INSN_18055737A
        
		entities += entities
		dstEntityManager2 += constant28

		INSN_180557102:
		entities += entities
		dstEntityManager2 += constant28

		Unity.Entities.EntityManager dstEntityManager3 = .DstEntityManager
		  = dstEntityManager3.

		[instruction error - managed method being called is null]

		INSN_180557143:
		local5 += 1
		ulong local27 = 0

		if (entities == 0)
            goto INSN_1805571A5
        endif

		INSN_1805571A5:

		if (local5 != 0)
            goto INSN_180557380
        endif

		if (local5 == 0)
            goto INSN_1805571C3
        endif
		System.Int32 -1 = 4294967295

		INSN_1805571C3:

		System.Collections.IEnumerator enumerator = .GetEnumerator()

		if (local27 < local31)
		    local27 += local27
		    local27 += 1
		endif
        
		  = enumerator.

		if (enumerator == 0)
            goto INSN_18055731E
        endif

		if (local27 >= local33)
            goto INSN_180557287
        endif
		local27 += local27
		local27 += 1

		INSN_180557287:
		  = local27.

		if (local27 != 0)
            goto INSN_1805572E6
        endif
		local27 += local27
		local27 += 312
		local27 += constant51
		local27 += local27
		local27 += 328
		local27 += constant51

		INSN_1805572E6:

		if (local27 == 0)
            goto INSN_18055738B
        endif
		endwhile
    
		goto INSN_180557396
    

		if (-1 == 0)
        goto INSN_180557362
    endif

		INSN_180557362:

		if (local5 != 0)
        goto INSN_18055739C
    endif
		endif

		return

		INSN_18055737A:
		throw new System.NullReferenceException()

		INSN_180557380:

		INSN_18055738B:

		INSN_180557396:
		throw new System.NullReferenceException()

		INSN_18055739C:



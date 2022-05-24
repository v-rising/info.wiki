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
                    goto INSN_183FBFEB6
                endif
		        local5 += 1
		    endif
            
		      = entities.

		    if (entities == 0)
                goto INSN_183FBFEFD
            endif

		    Unity.Entities.EntityManager dstEntityManager = conversionSystem.DstEntityManager

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_183FBFED0
            endif
		      = local5.

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle(local5) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		    [instruction error - managed method being called is null]

		    if (componentType == 0)
		    endwhile
            
		    goto INSN_183FC0072
            

		    Unity.Entities.EntityManager dstEntityManager2 = conversionSystem.DstEntityManager
		      = dstEntityManager2.

		    [instruction error - managed method being called is null]

		    INSN_183FBFEB6:
		    entities += entities
		    dstEntityManager2 += MultiListEnumerator`1

		    INSN_183FBFED0:

		    Unity.Entities.EntityManager dstEntityManager3 = conversionSystem.DstEntityManager
		      = dstEntityManager3.

		    [instruction error - managed method being called is null]

		    INSN_183FBFEFD:
		    local5 += 1

		    if (entities == 0)
                goto INSN_183FBFF5F
            endif

		    INSN_183FBFF5F:

		    if (local5 != 0)
                goto INSN_183FC0078
            endif

		    if (local5 == 0)
                goto INSN_183FBFF80
            endif
		    System.Int32 -1 = 4294967295

		    INSN_183FBFF80:

		    System.Collections.IEnumerator enumerator = .GetEnumerator()

		    if (enumerator != 0)

		        if (enumerator == 0)
		        else

		            if (enumerator == 0)
                        goto INSN_183FC0083
                    endif
		        endif
                
		          = enumerator.
		    endwhile
            
		    goto INSN_183FC008E
            

		    if (-1 == 0)
                goto INSN_183FC005A
            endif

		    INSN_183FC005A:

		    if (local5 != 0)
                goto INSN_183FC0094
            endif
		endif
        
		return

		INSN_183FC0072:
		throw new System.NullReferenceException()

		INSN_183FC0078:

		INSN_183FC0083:

		INSN_183FC008E:
		throw new System.NullReferenceException()

		INSN_183FC0094:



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
                    goto INSN_183FC0358
                endif
		        local5 += 1
		    endif
            
		      = entities.

		    if (entities == 0)
                goto INSN_183FC03B3
            endif

		    if (local5 < local18)
		        local5 += local5

		        if (local5 == local18)
                    goto INSN_183FC0372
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
        
		goto INSN_183FC05EA
        
		entities += entities
		dstEntityManager2 += constant28

		INSN_183FC0372:
		entities += entities
		dstEntityManager2 += constant28

		Unity.Entities.EntityManager dstEntityManager3 = .DstEntityManager
		  = dstEntityManager3.

		[instruction error - managed method being called is null]

		INSN_183FC03B3:
		local5 += 1
		ulong local27 = 0

		if (entities == 0)
            goto INSN_183FC0415
        endif

		INSN_183FC0415:

		if (local5 != 0)
            goto INSN_183FC05F0
        endif

		if (local5 == 0)
            goto INSN_183FC0433
        endif
		System.Int32 -1 = 4294967295

		INSN_183FC0433:

		System.Collections.IEnumerator enumerator = .GetEnumerator()

		if (local27 < local31)
		    local27 += local27
		    local27 += 1
		endif
        
		  = enumerator.

		if (enumerator == 0)
            goto INSN_183FC058E
        endif

		if (local27 >= local33)
            goto INSN_183FC04F7
        endif
		local27 += local27
		local27 += 1

		INSN_183FC04F7:
		  = local27.

		if (local27 != 0)
            goto INSN_183FC0556
        endif
		local27 += local27
		local27 += 312
		local27 += constant51
		local27 += local27
		local27 += 328
		local27 += constant51

		INSN_183FC0556:

		if (local27 == 0)
            goto INSN_183FC05FB
        endif
		endwhile
    
		goto INSN_183FC0606
    

		if (-1 == 0)
        goto INSN_183FC05D2
    endif

		INSN_183FC05D2:

		if (local5 != 0)
        goto INSN_183FC060C
    endif
		endif

		return

		INSN_183FC05EA:
		throw new System.NullReferenceException()

		INSN_183FC05F0:

		INSN_183FC05FB:

		INSN_183FC0606:
		throw new System.NullReferenceException()

		INSN_183FC060C:



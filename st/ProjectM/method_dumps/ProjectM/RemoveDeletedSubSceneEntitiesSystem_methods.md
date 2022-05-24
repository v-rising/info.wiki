Type: RemoveDeletedSubSceneEntitiesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeletedSubSceneEntitiesSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[0]
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.LinkedEntityGroup>()
		local4[0] = componentType
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(3, local4) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_184A03458
            endif
		endif
        
		local3[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		while (local2 < )

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		    System.Int32 length = .Length

		    if (local2 < length)

		        Unity.Entities.LinkedEntityGroup item = .Item

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean = .HasComponent<ProjectM.DestroyedDuringConversion>()

		        if (boolean == False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean2 = .Exists()

		            if (boolean2 != False)
                        goto INSN_184A0330A
                    endif
		        endif
                

		        .RemoveAt(local2) //(Int32 index)

		        INSN_184A0330A:
		        local2 += 1
		    endif
            
		    local2 += 1
		endwhile
        
		Unity.Entities.EntityQueryDesc[] local26 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyedDuringConversion>()
		local27[0] = componentType2
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(3, local27) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_184A0339C
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_184A03488
        endif

		INSN_184A0339C:
		local26[0] = entityQueryDesc2

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		.DestroyEntity()
		throw new System.MissingMethodException()

		if (local36 != 0)
            goto INSN_184A034B1
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_184A03458:

		INSN_184A03488:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184A034B1:



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeletedSubSceneEntitiesSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveDeletedSubSceneEntitiesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



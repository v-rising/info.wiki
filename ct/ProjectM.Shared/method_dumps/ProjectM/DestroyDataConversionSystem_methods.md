Type: DestroyDataConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDataConversionSystem
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.PrefabGuidComponent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDataConversionSystem
	System.Void AddComponentRecursively(UnityEngine.Transform transform)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		  = entities.
		  = entities.

		System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		if (iEnumerator == 0)
            goto INSN_183B5EC6A
        endif

		if (local4 < local11)
		    local4 += local4

		    if (local4 == local11)
                goto INSN_183B5EC50
            endif
		    local4 += 1
		endif
        
		  = local4.

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'DestroyData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'DestroyState' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		ulong local23 = 0

		..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		.AddComponents(local4, local23) //(Entity entity, ComponentTypes types)
		endwhile
    
		goto INSN_183B5ED05
    
		local4 += local4
		componentType2 += constant18

		INSN_183B5EC6A:
		ulong local27 = 0

		if (iEnumerator == 0)
        goto INSN_183B5ECAA
    endif

		INSN_183B5ECAA:

		if (local26 != 0)
        goto INSN_183B5ED0B
    endif

		System.Int32 childCount = .childCount

		if (local27 >= childCount)
        goto INSN_183B5ECF2
    endif

		UnityEngine.Transform child = .GetChild(local27) //(Int32 index)

		.AddComponentRecursively(child) //(Transform transform)
		local27 += 1

		INSN_183B5ECF2:
		return

		INSN_183B5ED05:
		throw new System.NullReferenceException()

		INSN_183B5ED0B:



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDataConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDataConversionSystem
	System.Void <OnUpdate>b__0_0(ProjectM.PrefabGuidComponent component)

		UnityEngine.Transform transform = component.transform

		this.AddComponentRecursively(transform) //(Transform transform)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDataConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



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
            goto INSN_181FFA4BA
        endif

		if (local4 < local11)
		    local4 += local4

		    if (local4 == local11)
                goto INSN_181FFA4A0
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
    
		goto INSN_181FFA555
    
		local4 += local4
		componentType2 += constant18

		INSN_181FFA4BA:
		ulong local27 = 0

		if (iEnumerator == 0)
        goto INSN_181FFA4FA
    endif

		INSN_181FFA4FA:

		if (local26 != 0)
        goto INSN_181FFA55B
    endif

		System.Int32 childCount = .childCount

		if (local27 >= childCount)
        goto INSN_181FFA542
    endif

		UnityEngine.Transform child = .GetChild(local27) //(Int32 index)

		.AddComponentRecursively(child) //(Transform transform)
		local27 += 1

		INSN_181FFA542:
		return

		INSN_181FFA555:
		throw new System.NullReferenceException()

		INSN_181FFA55B:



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



Type: RemoveECSTransformConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveECSTransformConversionSystem
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__1_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.PrefabGuidComponent>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnUpdate>b__1_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.RemoveECSTransform>()

		Unity.Entities.EntityQueryBuilder entities3 = .Entities
		  = entities3.
		  = entities3.
		  = entities3.
		  = entities3.

		Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithAll<ProjectM.RemoveECSTransformComponent>()
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		System.Int32 112 = 112
		  = entityQueryBuilder.
		  = entityQueryBuilder.

		..ctor(this, {'<OnUpdate>b__1_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<UnityEngine.Transform>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveECSTransformConversionSystem
	System.Void RemoveTranform(UnityEngine.Component component)
		ulong local3 = 0

		ProjectM.SyncedCollection synced = ProjectM.ConversionUtilities.GetSynced(component) //(Component component)
		  = .
		  = .
		  = .
		  = .

		[instruction error - managed method being called is null]

		if (local3 < constant14)
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.ComponentType componentType = .GetComponentType(local3) //(Int32 index)

		    System.Type managedType = .GetManagedType()

		    System.Boolean boolean = synced.ContainsComponent(managedType) //(Type type)

		    if (boolean != False)

		        System.String string = System.String.Format("Tried to remove transform component: {0} from a prefab: {1} in which it is also networked. You need to remove the networking from the component or not remove transform components.", managedType, component) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    local3 += 1
		endif
        

		if (1 == 0)
            goto INSN_181212FBB
        endif
		ulong local17 = 0

		Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity(component) //(Component component)

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager
		  = .
		  = .
		  = .
		  = .

		.RemoveComponent(primaryEntity, local17) //(Entity entity, ComponentTypes componentTypes)

		INSN_181212FBB:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveECSTransformConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveECSTransformConversionSystem
	static System.Void .cctor()
		Unity.Entities.ComponentType[] local0 = new Unity.Entities.ComponentType[8]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Translation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local0[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Rotation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local0[1] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Scale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local0[2] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'NonUniformScale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local0[3] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'LocalToWorld' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local0[4] = componentType5

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'LocalToParent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)
		local0[5] = componentType6

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'Parent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle7) //(Type type)
		local0[6] = componentType7

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'Child' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle8) //(Type type)
		local0[7] = componentType8
		ulong local33 = 0

		..ctor(local0) //(ComponentType[] componentType)
		. = local33
		. = local33
		. = local33
		. = local33
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveECSTransformConversionSystem
	System.Void <OnUpdate>b__1_0(Unity.Entities.Entity entity, ProjectM.PrefabGuidComponent prefabGuidComponent)

		if (prefabGuidComponent.RemoveTransformComponents != False)

		    this.RemoveTranform(prefabGuidComponent) //(Component component)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveECSTransformConversionSystem
	System.Void <OnUpdate>b__1_1(Unity.Entities.Entity entity, ProjectM.RemoveECSTransform removeComponent)

		this.RemoveTranform(removeComponent) //(Component component)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveECSTransformConversionSystem
	System.Void <OnUpdate>b__1_2(Unity.Entities.Entity entity, UnityEngine.Transform transform)

		this.RemoveTranform(transform) //(Component component)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveECSTransformConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



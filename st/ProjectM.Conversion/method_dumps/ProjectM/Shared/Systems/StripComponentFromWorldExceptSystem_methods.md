Type: StripComponentFromWorldExceptSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentFromWorldExceptSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.LoadToTargetWorld>()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'StripComponentFromWorldExceptBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local2[0] = componentType
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(3, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_181BE388C
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._Query = constant31
		return
		throw new System.NullReferenceException()

		INSN_181BE388C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentFromWorldExceptSystem
	System.Void OnUpdate()

		ProjectM.LoadToTargetWorld singleton = .GetSingleton<ProjectM.LoadToTargetWorld>()
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		ulong local6 = 0

		if (nativeArray > 0)
		    ulong local7 = 0
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Shared.StripComponentFromWorldExceptBuffer> buffer = this.GetBuffer<ProjectM.Shared.StripComponentFromWorldExceptBuffer>(local8) //(Entity entity)
		    ulong local11 = 0

		    System.Int32 length = this.Length

		    if (length > 0)

		        T item = this.Item

		        if (this == singleton)
		            ulong local14 = 0

		            System.Int32 typeIndexFromStableTypeHash = Unity.Entities.TypeManager.GetTypeIndexFromStableTypeHash()

		            .RemoveComponent(local14, local11) //(Entity e, ComponentType componentType)
		        endif
                
		        local11 += 1

		        System.Int32 length2 = this.Length
		    endif
            
		    local6 += 1
		    local7 += 8
		endif
        

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		[instruction error - managed method being called is null]

		this.Dispose()
		throw new System.MissingMethodException()
		ulong local23 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		this.RemoveComponent<ProjectM.Shared.StripComponentFromWorldExceptBuffer>(local23) //(EntityQuery entityQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentFromWorldExceptSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentFromWorldExceptSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.LoadToTargetWorld>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LoadToTargetWorld_1 = constant12
		return
		throw new System.NullReferenceException()



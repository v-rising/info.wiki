Type: MousePickSystem


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickSystem
	System.Void .ctor()
		ulong local1 = 0

		this.OnCreateForCompiler()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 1 = 1
		System.Int32 4 = 4

		..ctor(1, 4, local3) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local5 = 0
		this.SpringDatas = local2
		Unity.Collections.NativeArray`1<Unity.Physics.Extensions.MousePickSystem/SpringData> local6 = this.SpringDatas
		local6.m_Buffer = local5



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		Unity.Physics.Systems.BuildPhysicsWorld orCreateSystem = world.GetOrCreateSystem<Unity.Physics.Systems.BuildPhysicsWorld>()
		this.m_BuildPhysicsWorldSystem = orCreateSystem
		Unity.Entities.EntityQueryDesc[] local4 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MousePick' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType
		entityQueryDesc.All = local7

		if (componentType != 0)
		    local4[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this.m_MouseGroup = constant37
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 120 = 120
		ulong local3 = 0

		System.Int32 local4 = .CalculateEntityCount()

		if (local4 != 0)
		    ulong local5 = 0

		    Unity.Jobs.JobHandle local6 = .Dependency
		    Unity.Physics.Systems.BuildPhysicsWorld local7 = this.m_BuildPhysicsWorldSystem
		    Unity.Jobs.JobHandle local8 = local7.m_OutputDependency
		    ulong local9 = 0

		    [instruction error - managed method being called is null]
		    ulong local11 = 0
		    ulong local12 = 0

		    System.Boolean local14 = UnityEngine.Input.GetMouseButtonDown(local12) //(Int32 button)

		    if (local14 != False)
		        ulong local15 = 0

		        UnityEngine.Camera local16 = UnityEngine.Camera.main
		        ulong local17 = 0
		        ulong local18 = 0

		        System.Boolean local19 = UnityEngine.Object.op_Inequality(local16, local18) //(Object x, Object y)

		        if (local19 != False)
		            ulong local20 = 0

		            UnityEngine.Vector3 local21 = UnityEngine.Input.mousePosition
		            System.Single local22 = local21.z
		            ulong local23 = 0

		            UnityEngine.Camera local24 = UnityEngine.Camera.main
		            ulong local26 = 0
		            ulong local27 = 0

		            UnityEngine.Ray local28 = local23.ScreenPointToRay()
		            System.Int64 local29 = 3

		            Unity.Collections.NativeArray`1<Unity.Physics.Extensions.MousePick> local31 = local23.ToComponentDataArray<Unity.Physics.Extensions.MousePick>()
		            throw new System.MissingMethodException()
		            Unity.Physics.Systems.BuildPhysicsWorld local33 = this.m_BuildPhysicsWorldSystem
		            ulong local34 = 0
		            Unity.Physics.PhysicsWorld local35 = local33.PhysicsWorld
		              = local34.
		              = local34.
		              = local34.
		              = local34.
		              = local34.
		              = local34.
		            ulong local36 = 0

		            System.Int32 local37 = .NumDynamicBodies
		            Unity.Collections.NativeArray`1<Unity.Physics.Extensions.MousePickSystem/SpringData> local38 = this.SpringDatas
		            ulong local39 = 0
		            ulong local40 = 0

		            [instruction error - managed method being called is null]
		            ulong local41 = 0
		              = local37.

		            [instruction error - managed method being called is null]
		            ulong local42 = 0
		              = local37.

		            .set_Start()
		            ulong local43 = 0

		            [instruction error - managed method being called is null]
		            ulong local44 = 0
		              = local37.

		            [instruction error - managed method being called is null]
		              = local37.
		            ulong local45 = 0

		            [instruction error - managed method being called is null]
		            ulong local46 = 0
		              = local37.

		            .set_End()
		            ulong local47 = 0
		              = .

		            UnityEngine.Camera local48 = UnityEngine.Camera.main
		            ulong local49 = 0

		            System.Single local50 = local48.nearClipPlane
		            ulong local51 = 0

		            UnityEngine.Camera local52 = UnityEngine.Camera.main
		            ulong local53 = 0

		            UnityEngine.Transform local54 = local52.transform
		            ulong local55 = 0

		            UnityEngine.Vector3 local56 = .forward
		            ulong local57 = 0
		            System.Single local58 = local56.z

		            [instruction error - managed method being called is null]
		              = local58.
		              = local58.
		              = local58.
		              = local58.
		              = local58.
		              = local58.
		              = local58.
		              = local58.

		            if (local54 == 0)
		                  = local58.

		                Unity.Jobs.JobHandle local59 = Unity.Jobs.IJobExtensions.Schedule<Unity.Physics.Extensions.MousePickSystem/Pick>()
		                ulong local61 = 0

		                ..ctor()
		                ulong local63 = 0
		                this.PickJobHandle = local61

		                .Complete()
		            endif
                    
		            ulong local64 = 0
		            ulong local65 = 0

		            System.Boolean local66 = UnityEngine.Input.GetMouseButtonUp(local65) //(Int32 button)

		            if (local66 == False)
                        goto INSN_184CF5C1D
                    endif
		            Unity.Collections.NativeArray`1<Unity.Physics.Extensions.MousePickSystem/SpringData> local67 = this.SpringDatas
		            ulong local68 = 0
		            local67.m_Buffer = local68



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



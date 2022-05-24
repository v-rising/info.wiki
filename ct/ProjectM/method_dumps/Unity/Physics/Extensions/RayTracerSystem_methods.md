Type: RayTracerSystem


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracerSystem
	Unity.Physics.Extensions.RayTracerSystem/RayResult AddRequest(Unity.Physics.Extensions.RayTracerSystem/RayRequest req)
		ulong local2 = 0
		System.Int32 5 = 5
		System.Int32 2 = 2

		..ctor(5, 2) //(Int32 foreachCount, Allocator allocator)
		System.Single single = req.Up.z

		single.Add()
		System.Single single2 = req.Right.y

		single2.Add(local2) //(T item)
		this. = local2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracerSystem
	System.Boolean get_IsEnabled()
		return 



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracerSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		Unity.Physics.Systems.BuildPhysicsWorld orCreateSystem = world.GetOrCreateSystem<Unity.Physics.Systems.BuildPhysicsWorld>()
		this.m_BuildPhysicsWorldSystem = orCreateSystem
		System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayRequest> list = new System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayRequest>()

		list..ctor()
		this.m_Requests = list
		System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayResult> list2 = new System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayResult>()

		list2..ctor()
		this.m_Results = list2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracerSystem
	System.Void OnUpdate()
		ulong local1 = 0
		System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayRequest> m_Requests = this.m_Requests

		if (m_Requests != 0)

		    if ( != 0)

		        Unity.Jobs.JobHandle dependency = .Dependency
		        Unity.Physics.Systems.BuildPhysicsWorld m_BuildPhysicsWorldSystem = this.m_BuildPhysicsWorldSystem
		        Unity.Jobs.JobHandle m_OutputDependency = m_BuildPhysicsWorldSystem.m_OutputDependency

		        [instruction error - managed method being called is null]

		        base.set_Dependency()

		        Unity.Jobs.JobHandle dependency2 = .Dependency
		        ulong local13 = 0
		        System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayRequest> m_Requests2 = this.m_Requests

		        while (local13 < )
		            System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayResult> m_Results = this.m_Results
		            ulong local16 = 0

		            if ( <= local16)
		                ulong local17 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            endif
                    
		            T[] _items = m_Results._items
		            T local20 = _items[0]

		            Unity.Collections.NativeStream/Writer writer = local13.AsWriter()
		            System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayRequest> m_Requests3 = this.m_Requests
		              = writer.
		              = writer.
		              = writer.

		            if ( > 0)
                        goto INSN_1825B53C7
                    endif
		            ulong local23 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            INSN_1825B53C7:
		            T[] _items2 = m_Requests3._items
		            Unity.Physics.Systems.BuildPhysicsWorld m_BuildPhysicsWorldSystem2 = this.m_BuildPhysicsWorldSystem
		            T local26 = _items2[0]
		            T local27 = _items2[2]
		            T local28 = _items2[4]
		            T local29 = _items2[6]
		            T local30 = _items2[8]
		            T local31 = _items2[11]
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            System.Int32 numDynamicBodies = .NumDynamicBodies
		            System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayResult> m_Results2 = this.m_Results

		            if ( > 0)
                        goto INSN_1825B54C3
                    endif
		            ulong local36 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            INSN_1825B54C3:
		            T[] _items3 = m_Results2._items
		            T local39 = _items3[0]

		            [instruction error - managed method being called is null]

		            Unity.Jobs.JobHandle dependency3 = .Dependency
		            System.Int64 local42 = 3
		            this. = constant36
		            this. = local29
		            this. = constant36
		            this. = local29
		            this. = constant36
		            this. = local29
		            this. = constant36
		            this. = local29

		            if ( != 0)
                        goto INSN_1825B5510
                    endif
		            System.UInt32 local45 = local42 + 1
		            this. = constant36
		            this.m_StatePtr = dependency3

		            Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<Unity.Physics.Extensions.RayTracerSystem/RaycastJob>()

		            .Complete()

		            [instruction error - managed method being called is null]
		            local13 += 1
		            System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayRequest> m_Requests4 = this.m_Requests
		        endwhile
                

		        m_Requests4.Clear()
		        System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayResult> m_Results3 = this.m_Results

		        m_Results3.Clear()

		        base.set_Dependency()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracerSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



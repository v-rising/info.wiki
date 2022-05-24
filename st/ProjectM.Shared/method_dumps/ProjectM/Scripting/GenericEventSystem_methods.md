Type: GenericEventSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericEventSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GenericEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._EventQuery = constant20
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'GenericEventListener' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local7[0] = componentType2

		[instruction error - managed method being called is null]
		this._ListenerQuery = constant26

		Unity.Entities.World world = base.World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()
		this._ScriptMapper = existingSystem
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		base.RequireForUpdate(_EventQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericEventSystem
	System.Void OnUpdate()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    Unity.Collections.NativeArray`1<ProjectM.Scripting.GenericEvent> nativeArray = .ToComponentDataArray<ProjectM.Scripting.GenericEvent>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		    Unity.Collections.NativeArray`1<ProjectM.Scripting.GenericEventListener> nativeArray3 = .ToComponentDataArray<ProjectM.Scripting.GenericEventListener>()
		    ulong local10 = 0

		    if (ToComponentDataArray > 0)
		        ulong local11 = 0
		        ulong local12 = 0

		        if (constant9 > 0)
		            ulong local13 = 0
		            ulong local14 = 0

		            if ( == constant22)
		                ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		                _ScriptMapper.CallGenericEventFunction()
		            endif
                    
		            local12 += 1
		            local14 += 4
		            local13 += 8
		        endif
                
		        local10 += 1
		        local11 += 16
		    endif
            
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()
		endif
        
		ulong local20 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		this.DestroyEntity(local20) //(EntityQuery entityQuery)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericEventSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericEventSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



Type: PhysicsDebugSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsDebugSystem
	System.Void OnCreate()

		base.OnCreate()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TileModelComponent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant18
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsDebugSystem
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		  = entities.
		  = entities.
		  = entities.
		  = entities.
		Unity.Entities.EntityQueryBuilder/F_CC`2<ProjectM.Tiles.TileModelComponent,ProjectM.Network.NetworkedComponent> <>9__2_0 = ProjectM.Physics.PhysicsDebugSystem/<>c.<>9__2_0

		if (<>9__2_0 == 0)
		    ProjectM.Physics.PhysicsDebugSystem/<>c <>c = ProjectM.Physics.PhysicsDebugSystem/<>c.<>9
		    Unity.Entities.EntityQueryBuilder/F_CC`2<ProjectM.Tiles.TileModelComponent,ProjectM.Network.NetworkedComponent> f_CC = new Unity.Entities.EntityQueryBuilder/F_CC`2<ProjectM.Tiles.TileModelComponent,ProjectM.Network.NetworkedComponent>()

		    f_CC..ctor(<>c, {'<OnUpdate>b__2_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.Physics.PhysicsDebugSystem/<>c.<>9 = f_CC
		endif
        

		.ForEach<ProjectM.Tiles.TileModelComponent, ProjectM.Network.NetworkedComponent>(<>9__2_0) //(F_CC`2 action)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsDebugSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsDebugSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



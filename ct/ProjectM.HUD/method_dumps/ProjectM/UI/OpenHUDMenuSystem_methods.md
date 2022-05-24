Type: OpenHUDMenuSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OpenHUDMenuSystem
	ProjectM.UI.HUDMenuType get_CurrentMenuType()
		ProjectM.UI.HUDMenuType CurrentMenuType = this.<CurrentMenuType>k__BackingField
		return CurrentMenuType



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OpenHUDMenuSystem
	System.Void set_CurrentMenuType(ProjectM.UI.HUDMenuType value)
		this.<CurrentMenuType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OpenHUDMenuSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.UI.UICanvasBase>()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.OpenMenuEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant14

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OpenHUDMenuSystem
	System.Void OnUpdate()
		ProjectM.UI.OpenHUDMenuSystem/<>c__DisplayClass9_0 enumeratorInstance = new ProjectM.UI.OpenHUDMenuSystem/<>c__DisplayClass9_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.canvasBase = 0

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.UICanvasBase>()
		ProjectM.UI.UICanvasBase canvasBase = enumeratorInstance.canvasBase
		ulong local20 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(canvasBase, local20) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.EntityQueryBuilder entities2 = .Entities
		      = entities2.
		      = entities2.
		      = entities2.
		    Unity.Entities.EntityQuery _Query = this._Query
		      = entities2.

		    Unity.Entities.EntityQueryBuilder entityQueryBuilder = .With()
		    System.Int32 112 = 112
		      = entityQueryBuilder.
		      = entityQueryBuilder.
		      = entityQueryBuilder.
		      = entityQueryBuilder.

		    ..ctor(enumeratorInstance, {'<OnUpdate>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<ProjectM.UI.OpenMenuEvent>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OpenHUDMenuSystem
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<ProjectM.UI.HUDMenuType,ProjectM.UI.HUDMenu> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.UI.HUDMenuType,ProjectM.UI.HUDMenu>()

		dictionary..ctor()
		this._CachedHUDMenus = dictionary

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OpenHUDMenuSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



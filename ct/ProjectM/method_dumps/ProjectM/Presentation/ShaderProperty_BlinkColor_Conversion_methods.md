Type: ShaderProperty_BlinkColor_Conversion


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion
	System.Void OnUpdate()
		ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/<>c__DisplayClass1_0 enumeratorInstance = new ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/<>c__DisplayClass1_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> list = new System.Collections.Generic.List`1<UnityEngine.MeshRenderer>()

		list..ctor()
		enumeratorInstance.meshRenderers = list

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.HealthComponent>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.
		  = entities2.

		..ctor(enumeratorInstance, {'<OnUpdate>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.BlueprintDataComponent>()

		Unity.Entities.EntityQueryBuilder entities3 = .Entities
		System.Int32 112 = 112
		  = entities3.
		  = entities3.
		  = entities3.
		  = entities3.

		..ctor(enumeratorInstance, {'<OnUpdate>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Physics.PhysicsRubbleAuthoring>()

		Unity.Entities.EntityQueryBuilder entities4 = .Entities
		System.Int32 112 = 112
		  = entities4.
		  = entities4.
		  = entities4.
		  = entities4.

		..ctor(enumeratorInstance, {'<OnUpdate>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Presentation.WallpaperVariationComponent>()

		Unity.Entities.EntityQueryBuilder entities5 = .Entities
		  = entities5.
		  = entities5.
		  = entities5.
		System.Int32 112 = 112
		  = entities5.

		..ctor(enumeratorInstance, {'<OnUpdate>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.NetworkedSpawnChainChildAuthoring>()

		Unity.Entities.EntityQueryBuilder entities6 = .Entities
		System.Int32 112 = 112
		  = entities6.
		  = entities6.
		  = entities6.
		  = entities6.

		..ctor(enumeratorInstance, {'<OnUpdate>b__5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.ImpactMaterialComponent>()
		System.Collections.Generic.Dictionary`2<UnityEngine.Shader,ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/CachedShaderEntry> dictionary = new System.Collections.Generic.Dictionary`2<UnityEngine.Shader,ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/CachedShaderEntry>()

		dictionary..ctor()
		enumeratorInstance.shaderPropertyCache = dictionary

		Unity.Entities.EntityQueryBuilder entities7 = .Entities
		System.Int32 112 = 112
		  = entities7.
		  = entities7.
		  = entities7.
		  = entities7.

		..ctor(enumeratorInstance, {'<OnUpdate>b__6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<UnityEngine.MeshRenderer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion
	System.Void OnCreateForCompiler()

		base..ctor()
		return



Type: ConversionSettingsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionSettingsSystem
	static ProjectM.ApplicationConversionTarget get_ApplicationConversionTarget()

		UnityEngine.Debug.LogError("Attempting to fetch ApplicationConversionTarget before it's initialized. Make sure the fetching system runs after the converison target system") //(Object message)
		ProjectM.ApplicationConversionTarget _ConversionTarget = ProjectM.ConversionSettingsSystem._ConversionTarget
		return _ConversionTarget
		  = _ConversionTarget.
		return _ConversionTarget



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionSettingsSystem
	System.Void OnCreate()
		. = 1

		base.OnCreate()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionSettingsSystem
	System.Void OnUpdate()
		. = 1

		Unity.Entities.EntityQueryBuilder entities = .Entities
		  = entities.
		  = entities.
		  = entities.
		  = entities.
		Unity.Entities.EntityQueryBuilder/F_C`1<ProjectM.ConversionSettingsAsset> <>9__5_0 = ProjectM.ConversionSettingsSystem/<>c.<>9__5_0

		if (<>9__5_0 == 0)
		    ProjectM.ConversionSettingsSystem/<>c <>c = ProjectM.ConversionSettingsSystem/<>c.<>9
		    Unity.Entities.EntityQueryBuilder/F_C`1<ProjectM.ConversionSettingsAsset> f_C = new Unity.Entities.EntityQueryBuilder/F_C`1<ProjectM.ConversionSettingsAsset>()

		    f_C..ctor(<>c, {'<OnUpdate>b__5_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.ConversionSettingsSystem/<>c.<>9 = f_C
		endif
        

		.ForEach<ProjectM.ConversionSettingsAsset>(<>9__5_0) //(F_C`1 action)
		 += 4

		.ForEach<ProjectM.ConversionSettingsAsset>()
		ProjectM.ConversionSettingsSystem._ConversionTarget = ConversionSettingsSystem

		System.String string = System.String.Concat()

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionSettingsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionSettingsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



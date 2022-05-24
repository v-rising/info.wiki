Type: CloudCookieAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieAuthoring
	System.Void OnEnable()
		ulong local1 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)
		    ulong local3 = 0

		    ProjectM.CloudCookieEditorSingleton instance = ProjectM.CloudCookieEditorSingleton.Instance
		    System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring> cloudLights = instance.CloudLights

		    cloudLights.Add(this) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieAuthoring
	System.Void OnDisable()
		ulong local1 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)
		    ulong local3 = 0

		    ProjectM.CloudCookieEditorSingleton instance = ProjectM.CloudCookieEditorSingleton.Instance
		    System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring> cloudLights = instance.CloudLights

		    System.Boolean boolean = cloudLights.Remove(this) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single alpha = this.Alpha

		[instruction error - managed method being called is null]
		ProjectM.CloudWrapModeEnum wrapMode = this.WrapMode
		System.Int32 textureIndex = this.TextureIndex
		System.Int32 mipLevel = this.MipLevel
		System.Single size = this.Size

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 localScale = .localScale
		System.Boolean invertColors = this.InvertColors
		System.Single local20 =  * this.Scale

		System.Boolean boolean = .AddComponentData<ProjectM.CloudCookie>()

		if (this.CloudType == 1)

		    System.Boolean boolean2 = .AddComponent<ProjectM.CloudLight>(entity) //(Entity entity)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieAuthoring
	System.Void .ctor()
		this.Alpha = 1
		this.Scale = 1
		this.ThresholdMode = True
		this.Size = 10
		this.VolumetricMultiplier = 1

		base..ctor()
		return



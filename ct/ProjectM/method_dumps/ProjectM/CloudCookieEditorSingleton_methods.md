Type: CloudCookieEditorSingleton


	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieEditorSingleton
	static ProjectM.CloudCookieEditorSingleton get_Instance()
		ProjectM.CloudCookieEditorSingleton _Instance = ProjectM.CloudCookieEditorSingleton._Instance
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Instance, local2) //(Object x, Object y)

		if (boolean != False)

		    ProjectM.CloudCookieEditorSingleton cloudCookieEditorSingleton = UnityEngine.Object.FindObjectOfType<ProjectM.CloudCookieEditorSingleton>()
		    ProjectM.CloudCookieEditorSingleton._Instance = cloudCookieEditorSingleton
		endif
        
		ProjectM.CloudCookieEditorSingleton _Instance2 = ProjectM.CloudCookieEditorSingleton._Instance
		ulong local7 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_Instance2, local7) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1824732EE
        endif
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor("CloudCookieLightEditorSingleton") //(String name)
		System.Int32 61 = 61

		gameObject.hideFlags = 61

		ProjectM.CloudCookieEditorSingleton cloudCookieEditorSingleton2 = gameObject.AddComponent<ProjectM.CloudCookieEditorSingleton>()
		ProjectM.CloudCookieEditorSingleton._Instance = cloudCookieEditorSingleton2

		INSN_1824732EE:
		ProjectM.CloudCookieEditorSingleton _Instance3 = ProjectM.CloudCookieEditorSingleton._Instance
		return _Instance3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieEditorSingleton
	System.Void AddCloudCookie(ProjectM.CloudCookieAuthoring cloudCookie)
		System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring> cloudLights = this.CloudLights

		cloudLights.Add(cloudCookie) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieEditorSingleton
	System.Void RemoveCloudCookie(ProjectM.CloudCookieAuthoring cloudCookie)
		System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring> cloudLights = this.CloudLights

		System.Boolean boolean = cloudLights.Remove(cloudCookie) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieEditorSingleton
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring> list = new System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring>()

		list..ctor()
		this.CloudLights = list

		base..ctor()
		return



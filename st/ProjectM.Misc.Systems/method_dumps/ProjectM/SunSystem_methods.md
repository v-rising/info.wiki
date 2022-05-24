Type: SunSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SunSystem
	System.Void OnCreate()

		ProjectM.SunBehaviour sunBehaviour = UnityEngine.Object.FindObjectOfType<ProjectM.SunBehaviour>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sunBehaviour, local4) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Debug.LogError("No sun gameobject found in scene!") //(Object message)
		endif
        
		this.SunBehaviour = sunBehaviour
		ProjectM.SunBehaviour sunBehaviour2 = this.SunBehaviour

		UnityEngine.Transform transform = sunBehaviour2.transform

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single = eulerAngles.z

		[instruction error - managed method being called is null]
		  = single.

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean2 = .AddComponentData<ProjectM.Sun>()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		ProjectM.CloudCookieLight component = sunBehaviour.GetComponent<ProjectM.CloudCookieLight>()

		.AddComponentObject(entity, component) //(Entity entity, Object componentData)

		.SetSingleton<ProjectM.Sun>()

		base.RequireSingletonForUpdate<ProjectM.DayNightCycle>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SunSystem
	System.Void OnUpdate()

		ProjectM.DayNightCycle singleton = .GetSingleton<ProjectM.DayNightCycle>()
		System.Single dayNightCycleStartTime = singleton.DayNightCycleStartTime
		System.Single morningMoodTransitionDurationBeforeSunrise = singleton.MorningMoodTransitionDurationBeforeSunrise
		System.Single morningShadowTransitionDurationBeforeSunrise = singleton.MorningShadowTransitionDurationBeforeSunrise

		System.Single timeSinceMidnight = .TimeSinceMidnight

		System.Single timeSinceDayStart = .TimeSinceDayStart
		ProjectM.SunBehaviour sunBehaviour = this.SunBehaviour
		UnityEngine.Transform sunParent = sunBehaviour.SunParent

		UnityEngine.Vector3 localEulerAngles = .localEulerAngles
		System.Single single = localEulerAngles.z
		single = timeSinceDayStart
		ProjectM.SunBehaviour sunBehaviour2 = this.SunBehaviour
		System.Single local21 = single * 360
		UnityEngine.Transform sunParent2 = sunBehaviour2.SunParent

		sunParent2.set_localEulerAngles()

		System.Single eveningShadowTransitionStart = .EveningShadowTransitionStart

		System.Single eveningShadowTransitionEnd = .EveningShadowTransitionEnd

		if (eveningShadowTransitionEnd > timeSinceMidnight)

		    System.Single eveningShadowTransitionStart2 = .EveningShadowTransitionStart

		    System.Single eveningShadowTransitionDuration = .EveningShadowTransitionDuration
		else

		    System.Single morningShadowTransitionStart = .MorningShadowTransitionStart

		    System.Single morningShadowTransitionEnd = .MorningShadowTransitionEnd

		    if (morningShadowTransitionEnd <= timeSinceMidnight)
                goto INSN_1811AEAA7
            endif

		    System.Single morningShadowTransitionStart2 = .MorningShadowTransitionStart
		    ulong local38 = 0

		    System.Single morningShadowTransitionDuration = .MorningShadowTransitionDuration
		endif
        

		..ctor(local38) //(T value)

		INSN_1811AEAA7:

		if ( == 0)
            goto INSN_1811AEAE5
        endif

		System.Single value = .Value
		ulong local41 = 0

		INSN_1811AEAE5:
		ProjectM.SunBehaviour sunBehaviour3 = this.SunBehaviour

		UnityEngine.Transform transform = sunBehaviour3.transform

		UnityEngine.Vector3 localEulerAngles2 = .localEulerAngles
		System.Single single2 = localEulerAngles2.z
		value = timeSinceMidnight
		ProjectM.SunBehaviour sunBehaviour4 = this.SunBehaviour
		System.Single highestEulerX = sunBehaviour4.HighestEulerX
		System.Single lowestEulerX = sunBehaviour4.LowestEulerX

		System.Single single3 = UnityEngine.Mathf.Lerp(lowestEulerX, highestEulerX, local41) //(Single a, Single b, Single t)
		ProjectM.SunBehaviour sunBehaviour5 = this.SunBehaviour

		UnityEngine.Transform transform2 = sunBehaviour5.transform

		transform2.set_localEulerAngles()
		ProjectM.SunBehaviour sunBehaviour6 = this.SunBehaviour

		UnityEngine.Transform transform3 = sunBehaviour6.transform

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single4 = eulerAngles.z

		[instruction error - managed method being called is null]
		  = single4.

		.SetSingleton<ProjectM.Sun>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SunSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SunSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Sun>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_Sun_5 = constant13
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_6 = constant19
		return
		throw new System.NullReferenceException()



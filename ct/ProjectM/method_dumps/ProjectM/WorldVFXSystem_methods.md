Type: WorldVFXSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.HybridCameraData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSystem
	System.Void OnDestroy()

		if (this._CallbackNeedsCleanup != False)
		    System.Action`1<UnityEngine.Rendering.VolumeStack> onVolumeStackUpdated = UnityEngine.Rendering.VolumeManager.OnVolumeStackUpdated
		    System.Action`1<UnityEngine.Rendering.VolumeStack> action = new System.Action`1<UnityEngine.Rendering.VolumeStack>()

		    action..ctor(this, {'OnVolumeStackUpdateWorldVFX' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Remove(onVolumeStackUpdated, action) //(Delegate source, Delegate value)
		    ulong local5 = 0

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_18272A5B2
                endif
		    endif
            
		     += 8
		    UnityEngine.Rendering.VolumeManager.s_Instance = local5
		endif
        
		return

		INSN_18272A5B2:



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSystem
	System.Void OnVolumeStackUpdateWorldVFX(UnityEngine.Rendering.VolumeStack volumeStack)

		UnityEngine.Rendering.HighDefinition.WorldVFXVolumeComponent component = volumeStack.GetComponent<UnityEngine.Rendering.HighDefinition.WorldVFXVolumeComponent>()
		System.Single single = this._SnowMinMaxSpawnRate.y
		UnityEngine.Rendering.ClampedFloatParameter snow = component.Snow

		System.Single value = snow.value
		UnityEngine.VFX.Utility.ExposedProperty _SnowSpawnRateProp = this._SnowSpawnRateProp
		UnityEngine.VFX.VisualEffect _SnowEffect = this._SnowEffect

		System.Int32 int32 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_SnowSpawnRateProp) //(ExposedProperty parameter)

		_SnowEffect.SetFloat(int32, single) //(Int32 nameID, Single f)
		UnityEngine.Rendering.ClampedFloatParameter rain = component.Rain

		System.Single value2 = rain.value
		UnityEngine.VFX.Utility.ExposedProperty _RainSpawnRateProp = this._RainSpawnRateProp
		UnityEngine.VFX.VisualEffect _RainEffect = this._RainEffect
		value = value2

		System.Int32 int322 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_RainSpawnRateProp) //(ExposedProperty parameter)
		single = local14

		_RainEffect.SetFloat(int322, single) //(Int32 nameID, Single f)
		UnityEngine.Rendering.ClampedFloatParameter dustParticles = component.DustParticles

		System.Single value3 = dustParticles.value
		UnityEngine.VFX.Utility.ExposedProperty _DustSpawnRateProp = this._DustSpawnRateProp
		UnityEngine.VFX.VisualEffect _DustEffect = this._DustEffect
		value = value3

		System.Int32 int323 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_DustSpawnRateProp) //(ExposedProperty parameter)
		single = local23

		_DustEffect.SetFloat(int323, single) //(Int32 nameID, Single f)
		UnityEngine.Rendering.ClampedFloatParameter startVaultAmbience = component.StartVaultAmbience

		System.Single value4 = startVaultAmbience.value
		UnityEngine.VFX.Utility.ExposedProperty _StartVaultSpawnRateProp = this._StartVaultSpawnRateProp
		UnityEngine.VFX.VisualEffect _StartVaultEffect = this._StartVaultEffect
		value = value4

		System.Int32 int324 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_StartVaultSpawnRateProp) //(ExposedProperty parameter)
		single = local32

		_StartVaultEffect.SetFloat(int324, single) //(Int32 nameID, Single f)
		UnityEngine.Rendering.ClampedFloatParameter farbaneAmbience = component.FarbaneAmbience

		System.Single value5 = farbaneAmbience.value
		UnityEngine.VFX.Utility.ExposedProperty _FarbaneSpawnRateProp = this._FarbaneSpawnRateProp
		UnityEngine.VFX.VisualEffect _FarbaneEffect = this._FarbaneEffect
		value = value5

		System.Int32 int325 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_FarbaneSpawnRateProp) //(ExposedProperty parameter)
		single = local41

		_FarbaneEffect.SetFloat(int325, single) //(Int32 nameID, Single f)
		UnityEngine.Rendering.ClampedFloatParameter dunleyAmbience = component.DunleyAmbience

		System.Single value6 = dunleyAmbience.value
		UnityEngine.VFX.Utility.ExposedProperty _DunleySpawnRateProp = this._DunleySpawnRateProp
		UnityEngine.VFX.VisualEffect _DunleyEffect = this._DunleyEffect
		value = value6

		System.Int32 int326 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_DunleySpawnRateProp) //(ExposedProperty parameter)
		single = local50

		_DunleyEffect.SetFloat(int326, single) //(Int32 nameID, Single f)
		UnityEngine.Rendering.ClampedFloatParameter cursedForestAmbience = component.CursedForestAmbience

		System.Single value7 = cursedForestAmbience.value
		UnityEngine.VFX.Utility.ExposedProperty _CursedForestSpawnRateProp = this._CursedForestSpawnRateProp
		UnityEngine.VFX.VisualEffect _CursedForestEffect = this._CursedForestEffect
		value = value7

		System.Int32 int327 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_CursedForestSpawnRateProp) //(ExposedProperty parameter)
		single = local59

		_CursedForestEffect.SetFloat(int327, single) //(Int32 nameID, Single f)
		UnityEngine.Rendering.ClampedFloatParameter silverlightHillsAmbience = component.SilverlightHillsAmbience

		System.Single value8 = silverlightHillsAmbience.value
		UnityEngine.VFX.Utility.ExposedProperty _SilverlightHillsSpawnRateProp = this._SilverlightHillsSpawnRateProp
		UnityEngine.VFX.VisualEffect _SilverlightHillsEffect = this._SilverlightHillsEffect
		value = value8

		System.Int32 int328 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_SilverlightHillsSpawnRateProp) //(ExposedProperty parameter)
		single = local68

		_SilverlightHillsEffect.SetFloat(int328, single) //(Int32 nameID, Single f)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSystem
	System.Void OnUpdate()
		ulong local1 = 0

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.HybridCameraInstancedTag>(singletonEntity) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    ProjectM.GraphicsSettingsManager.InitializeGameSettings()

		    ProjectM.WorldVFXSettingsAsset worldVFXSettingsAsset = UnityEngine.Resources.Load<ProjectM.WorldVFXSettingsAsset>("WorldVFXSettings") //(String path)
		    ulong local9 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.HybridCamera sharedComponentData = this.GetSharedComponentData<ProjectM.HybridCamera>(local9) //(Entity entity)

		    System.Boolean boolean2 = UnityEngine.Object.op_Implicit()

		    if (boolean2 != False)

		        ProjectM.HybridCamera sharedComponentData2 = .GetSharedComponentData<ProjectM.HybridCamera>(12.344670295715332, 4.040999889373779, -94.34500122070312) //(Entity entity)
		        UnityEngine.GameObject snowVFXPrefab = worldVFXSettingsAsset.SnowVFXPrefab

		        UnityEngine.Transform transform = .transform

		        UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(snowVFXPrefab, transform) //(T original, Transform parent)
		        this._SnowVFX = gameObject
		        UnityEngine.GameObject _SnowVFX = this._SnowVFX
		        ulong local20 = 0

		        UnityEngine.Transform transform2 = _SnowVFX.transform

		        transform2.position = local20
		        UnityEngine.GameObject _SnowVFX2 = this._SnowVFX
		        ulong local24 = 0

		        UnityEngine.Transform transform3 = _SnowVFX2.transform

		        transform3.rotation = local24
		        UnityEngine.GameObject _SnowVFX3 = this._SnowVFX

		        UnityEngine.VFX.VisualEffect component = _SnowVFX3.GetComponent<UnityEngine.VFX.VisualEffect>()
		        this._SnowEffect = component

		        UnityEngine.VFX.Utility.ExposedProperty exposedProperty = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("Constant Spawn Rate") //(String name)
		        this._SnowSpawnRateProp = exposedProperty
		        UnityEngine.VFX.VisualEffect _SnowEffect = this._SnowEffect
		        ulong local32 = 0

		        UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		        _SnowEffect.SetVector2()
		        System.Single single = worldVFXSettingsAsset.SnowMinMaxSpawnRate.y
		        UnityEngine.Vector2 snowMinMaxSpawnRate = worldVFXSettingsAsset.SnowMinMaxSpawnRate

		        [instruction error - managed method being called is null]
		        this._SnowMinMaxSpawnRate = snowMinMaxSpawnRate
		        this._SnowMinMaxSpawnRate.y = single
		        UnityEngine.GameObject rainVFXPrefab = worldVFXSettingsAsset.RainVFXPrefab

		        UnityEngine.Transform transform4 = _SnowEffect.transform

		        UnityEngine.GameObject gameObject2 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(rainVFXPrefab, transform4) //(T original, Transform parent)
		        this._RainVFX = gameObject2
		        UnityEngine.GameObject _RainVFX = this._RainVFX
		        ulong local43 = 0

		        UnityEngine.Transform transform5 = _RainVFX.transform

		        transform5.position = local43
		        UnityEngine.GameObject _RainVFX2 = this._RainVFX
		        ulong local47 = 0

		        UnityEngine.Transform transform6 = _RainVFX2.transform

		        transform6.rotation = local47
		        UnityEngine.GameObject _RainVFX3 = this._RainVFX

		        UnityEngine.VFX.VisualEffect component2 = _RainVFX3.GetComponent<UnityEngine.VFX.VisualEffect>()
		        this._RainEffect = component2

		        UnityEngine.VFX.Utility.ExposedProperty exposedProperty2 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("Constant Spawn Rate") //(String name)
		        this._RainSpawnRateProp = exposedProperty2
		        UnityEngine.VFX.VisualEffect _RainEffect = this._RainEffect
		        ulong local55 = 0

		        UnityEngine.Vector2 zero2 = UnityEngine.Vector2.zero

		        _RainEffect.SetVector2()
		        System.Single single2 = worldVFXSettingsAsset.RainMinMaxSpawnRate.y
		        UnityEngine.Vector2 rainMinMaxSpawnRate = worldVFXSettingsAsset.RainMinMaxSpawnRate

		        [instruction error - managed method being called is null]
		        this._RainMinMaxSpawnRate = rainMinMaxSpawnRate
		        this._RainMinMaxSpawnRate.y = single2
		        UnityEngine.GameObject dustParticleVFXPrefab = worldVFXSettingsAsset.DustParticleVFXPrefab

		        UnityEngine.Transform transform7 = _RainEffect.transform

		        UnityEngine.GameObject gameObject3 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(dustParticleVFXPrefab, transform7) //(T original, Transform parent)
		        this._DustVFX = gameObject3
		        UnityEngine.GameObject _DustVFX = this._DustVFX
		        ulong local66 = 0

		        UnityEngine.Transform transform8 = _DustVFX.transform

		        transform8.position = local66
		        UnityEngine.GameObject _DustVFX2 = this._DustVFX
		        ulong local70 = 0

		        UnityEngine.Transform transform9 = _DustVFX2.transform

		        transform9.rotation = local70
		        UnityEngine.GameObject _DustVFX3 = this._DustVFX

		        UnityEngine.VFX.VisualEffect component3 = _DustVFX3.GetComponent<UnityEngine.VFX.VisualEffect>()
		        this._DustEffect = component3

		        UnityEngine.VFX.Utility.ExposedProperty exposedProperty3 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("Constant Spawn Rate") //(String name)
		        this._DustSpawnRateProp = exposedProperty3
		        System.Single single3 = worldVFXSettingsAsset.DustParticleMinMaxSpawnRate.y
		        UnityEngine.Vector2 dustParticleMinMaxSpawnRate = worldVFXSettingsAsset.DustParticleMinMaxSpawnRate

		        [instruction error - managed method being called is null]
		        this._DustMinMaxSpawnRate = dustParticleMinMaxSpawnRate
		        this._DustMinMaxSpawnRate.y = single3
		        UnityEngine.GameObject startVaultAmbienceVFXPrefab = worldVFXSettingsAsset.StartVaultAmbienceVFXPrefab

		        UnityEngine.Transform transform10 = .transform

		        UnityEngine.GameObject gameObject4 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(startVaultAmbienceVFXPrefab, transform10) //(T original, Transform parent)
		        this._StartVaultVFX = gameObject4
		        UnityEngine.GameObject _StartVaultVFX = this._StartVaultVFX
		        ulong local85 = 0

		        UnityEngine.Transform transform11 = _StartVaultVFX.transform

		        transform11.position = local85
		        UnityEngine.GameObject _StartVaultVFX2 = this._StartVaultVFX
		        ulong local89 = 0

		        UnityEngine.Transform transform12 = _StartVaultVFX2.transform

		        transform12.rotation = local89
		        UnityEngine.GameObject _StartVaultVFX3 = this._StartVaultVFX

		        UnityEngine.VFX.VisualEffect component4 = _StartVaultVFX3.GetComponent<UnityEngine.VFX.VisualEffect>()
		        this._StartVaultEffect = component4

		        UnityEngine.VFX.Utility.ExposedProperty exposedProperty4 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("Constant Spawn Rate") //(String name)
		        this._StartVaultSpawnRateProp = exposedProperty4
		        System.Single single4 = worldVFXSettingsAsset.StartVaultMinMaxSpawnRate.y
		        UnityEngine.Vector2 startVaultMinMaxSpawnRate = worldVFXSettingsAsset.StartVaultMinMaxSpawnRate

		        [instruction error - managed method being called is null]
		        this._StartVaultMinMaxSpawnRate = startVaultMinMaxSpawnRate
		        this._StartVaultMinMaxSpawnRate.y = single4
		        UnityEngine.GameObject farbaneAmbienceVFXPrefab = worldVFXSettingsAsset.FarbaneAmbienceVFXPrefab

		        UnityEngine.Transform transform13 = .transform

		        UnityEngine.GameObject gameObject5 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(farbaneAmbienceVFXPrefab, transform13) //(T original, Transform parent)
		        this._FarbaneVFX = gameObject5
		        UnityEngine.GameObject _FarbaneVFX = this._FarbaneVFX
		        ulong local104 = 0

		        UnityEngine.Transform transform14 = _FarbaneVFX.transform

		        transform14.position = local104
		        UnityEngine.GameObject _FarbaneVFX2 = this._FarbaneVFX
		        ulong local108 = 0

		        UnityEngine.Transform transform15 = _FarbaneVFX2.transform

		        transform15.rotation = local108
		        UnityEngine.GameObject _FarbaneVFX3 = this._FarbaneVFX

		        UnityEngine.VFX.VisualEffect component5 = _FarbaneVFX3.GetComponent<UnityEngine.VFX.VisualEffect>()
		        this._FarbaneEffect = component5

		        UnityEngine.VFX.Utility.ExposedProperty exposedProperty5 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("Constant Spawn Rate") //(String name)
		        this._FarbaneSpawnRateProp = exposedProperty5
		        System.Single single5 = worldVFXSettingsAsset.FarbaneMinMaxSpawnRate.y
		        UnityEngine.Vector2 farbaneMinMaxSpawnRate = worldVFXSettingsAsset.FarbaneMinMaxSpawnRate

		        [instruction error - managed method being called is null]
		        this._FarbaneMinMaxSpawnRate = farbaneMinMaxSpawnRate
		        this._FarbaneMinMaxSpawnRate.y = single5
		        UnityEngine.GameObject dunleyAmbienceVFXPrefab = worldVFXSettingsAsset.DunleyAmbienceVFXPrefab

		        UnityEngine.Transform transform16 = .transform

		        UnityEngine.GameObject gameObject6 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(dunleyAmbienceVFXPrefab, transform16) //(T original, Transform parent)
		        this._DunleyVFX = gameObject6
		        UnityEngine.GameObject _DunleyVFX = this._DunleyVFX
		        ulong local123 = 0

		        UnityEngine.Transform transform17 = _DunleyVFX.transform

		        transform17.position = local123
		        UnityEngine.GameObject _DunleyVFX2 = this._DunleyVFX
		        ulong local127 = 0

		        UnityEngine.Transform transform18 = _DunleyVFX2.transform

		        transform18.rotation = local127
		        UnityEngine.GameObject _DunleyVFX3 = this._DunleyVFX

		        UnityEngine.VFX.VisualEffect component6 = _DunleyVFX3.GetComponent<UnityEngine.VFX.VisualEffect>()
		        this._DunleyEffect = component6

		        UnityEngine.VFX.Utility.ExposedProperty exposedProperty6 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("Constant Spawn Rate") //(String name)
		        this._DunleySpawnRateProp = exposedProperty6
		        System.Single single6 = worldVFXSettingsAsset.DunleyMinMaxSpawnRate.y
		        UnityEngine.Vector2 dunleyMinMaxSpawnRate = worldVFXSettingsAsset.DunleyMinMaxSpawnRate

		        [instruction error - managed method being called is null]
		        this._DunleyMinMaxSpawnRate = dunleyMinMaxSpawnRate
		        this._DunleyMinMaxSpawnRate.y = single6
		        UnityEngine.GameObject cursedForestAmbienceVFXPrefab = worldVFXSettingsAsset.CursedForestAmbienceVFXPrefab

		        UnityEngine.Transform transform19 = .transform

		        UnityEngine.GameObject gameObject7 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(cursedForestAmbienceVFXPrefab, transform19) //(T original, Transform parent)
		        this._CursedForestVFX = gameObject7
		        UnityEngine.GameObject _CursedForestVFX = this._CursedForestVFX
		        ulong local142 = 0

		        UnityEngine.Transform transform20 = _CursedForestVFX.transform

		        transform20.position = local142
		        UnityEngine.GameObject _CursedForestVFX2 = this._CursedForestVFX
		        ulong local146 = 0

		        UnityEngine.Transform transform21 = _CursedForestVFX2.transform

		        transform21.rotation = local146
		        UnityEngine.GameObject _CursedForestVFX3 = this._CursedForestVFX

		        UnityEngine.VFX.VisualEffect component7 = _CursedForestVFX3.GetComponent<UnityEngine.VFX.VisualEffect>()
		        this._CursedForestEffect = component7

		        UnityEngine.VFX.Utility.ExposedProperty exposedProperty7 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("Constant Spawn Rate") //(String name)
		        this._CursedForestSpawnRateProp = exposedProperty7
		        System.Single single7 = worldVFXSettingsAsset.CursedForestMinMaxSpawnRate.y
		        UnityEngine.Vector2 cursedForestMinMaxSpawnRate = worldVFXSettingsAsset.CursedForestMinMaxSpawnRate

		        [instruction error - managed method being called is null]
		        this._CursedForestMinMaxSpawnRate = cursedForestMinMaxSpawnRate
		        this._CursedForestMinMaxSpawnRate.y = single7
		        UnityEngine.GameObject silverlightHillsAmbienceVFXPrefab = worldVFXSettingsAsset.SilverlightHillsAmbienceVFXPrefab

		        UnityEngine.Transform transform22 = .transform

		        UnityEngine.GameObject gameObject8 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(silverlightHillsAmbienceVFXPrefab, transform22) //(T original, Transform parent)
		        this._SilverlightHillsVFX = gameObject8
		        UnityEngine.GameObject _SilverlightHillsVFX = this._SilverlightHillsVFX
		        ulong local161 = 0

		        UnityEngine.Transform transform23 = _SilverlightHillsVFX.transform

		        transform23.position = local161
		        UnityEngine.GameObject _SilverlightHillsVFX2 = this._SilverlightHillsVFX
		        ulong local165 = 0

		        UnityEngine.Transform transform24 = _SilverlightHillsVFX2.transform

		        transform24.rotation = local165
		        UnityEngine.GameObject _SilverlightHillsVFX3 = this._SilverlightHillsVFX

		        UnityEngine.VFX.VisualEffect component8 = _SilverlightHillsVFX3.GetComponent<UnityEngine.VFX.VisualEffect>()
		        this._SilverlightHillsEffect = component8

		        UnityEngine.VFX.Utility.ExposedProperty exposedProperty8 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("Constant Spawn Rate") //(String name)
		        this._SilverlightHillsSpawnRateProp = exposedProperty8
		        System.Single single8 = worldVFXSettingsAsset.SilverlightHillsMinMaxSpawnRate.y
		        UnityEngine.Vector2 silverlightHillsMinMaxSpawnRate = worldVFXSettingsAsset.SilverlightHillsMinMaxSpawnRate

		        [instruction error - managed method being called is null]
		        this._SilverlightHillsMinMaxSpawnRate = silverlightHillsMinMaxSpawnRate
		        this._SilverlightHillsMinMaxSpawnRate.y = single8
		        System.Action`1<UnityEngine.Rendering.VolumeStack> onVolumeStackUpdated = UnityEngine.Rendering.VolumeManager.OnVolumeStackUpdated
		        System.Action`1<UnityEngine.Rendering.VolumeStack> action = new System.Action`1<UnityEngine.Rendering.VolumeStack>()

		        action..ctor(this, {'OnVolumeStackUpdateWorldVFX' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Delegate delegate = System.Delegate.Combine(onVolumeStackUpdated, action) //(Delegate a, Delegate b)

		        if (delegate != 0)

		            if (delegate == 0)
                        goto INSN_18272B23B
                    endif
		        endif
                
		         += 8
		        UnityEngine.Rendering.VolumeManager.s_Instance = local1
		        this._CallbackNeedsCleanup = True
		    else

		        UnityEngine.Debug.LogError("Camera was null in WorldVFXSystem OnUpdate(). World VFX will not spawn") //(Object message)
		    endif
            
		    ulong local181 = 0

		    base.Enabled = local181
		endif
        
		return

		INSN_18272B23B:



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_HybridCameraData_36 = constant12
		return
		throw new System.NullReferenceException()



Type: ParticlePool


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticlePool
	System.Void .ctor(UnityEngine.Transform parent)

		base..ctor()
		this.Parent = parent
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>>()

		dictionary..ctor()
		this._PrefabToInstanceQueue = dictionary
		System.Collections.Generic.Dictionary`2<System.Int32,UnityEngine.GameObject> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int32,UnityEngine.GameObject>()

		dictionary2..ctor()
		this._InstanceIdToGameObject = dictionary2
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary3 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary3..ctor()
		this._InstanceToPrefab = dictionary3
		UnityEngine.MaterialPropertyBlock materialPropertyBlock = new UnityEngine.MaterialPropertyBlock()

		materialPropertyBlock..ctor()
		this._HideOutsideVisionBlock = materialPropertyBlock
		UnityEngine.MaterialPropertyBlock _HideOutsideVisionBlock = this._HideOutsideVisionBlock
		System.Int32 outsideVision = ProjectM.Sequencer.ParticlePool.OutsideVision
		System.Int32 1 = 1

		_HideOutsideVisionBlock.SetInt(outsideVision, 1) //(Int32 nameID, Int32 value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticlePool
	System.Boolean HasInstanceReady(UnityEngine.GameObject prefab)

		System.Int32 instanceID = prefab.GetInstanceID()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> _PrefabToInstanceQueue = this._PrefabToInstanceQueue

		System.Boolean boolean = _PrefabToInstanceQueue.TryGetValue()

		if (boolean == False)
		    return boolean
		endif
        
		System.Boolean local7 =  > 0
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticlePool
	UnityEngine.GameObject GetInstance(UnityEngine.GameObject prefab, System.Boolean hideOutsideVision, System.Single playbackSpeed, System.Boolean& instantiatedPrefab)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0

		System.Int32 instanceID = prefab.GetInstanceID()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> _PrefabToInstanceQueue = this._PrefabToInstanceQueue

		System.Boolean boolean = _PrefabToInstanceQueue.TryGetValue(instanceID, local5) //(TKey key, TValue& value)

		if (boolean != False)

		    if ( > local5)

		        System.Int32 int32 = local5.Dequeue()
		        System.Collections.Generic.Dictionary`2<System.Int32,UnityEngine.GameObject> _InstanceIdToGameObject = this._InstanceIdToGameObject

		        UnityEngine.GameObject item = _InstanceIdToGameObject.Item
		        ulong local15 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(item, local15) //(Object x, Object y)

		        if (boolean2 != False)

		            ProjectM.ParticleSettings component = item.GetComponent<ProjectM.ParticleSettings>()
		            ulong local19 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component, local19) //(Object x, Object y)

		            if (boolean3 != False)
                        goto INSN_184B6842B
                    endif

		            System.String name = prefab.name

		            System.String string = System.String.Format("particleSettings WAS NULL! for {0} prefab: {1}", item, name) //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.LogError(string, prefab) //(Object message, Object context)
		        endif
                

		        System.String name2 = prefab.name

		        System.String string2 = System.String.Concat("INSTANCE WAS NULL! for prefab: ", name2) //(String str0, String str1)

		        UnityEngine.Debug.LogError(string2, prefab) //(Object message, Object context)
		    endif
            

		    UnityEngine.GameObject gameObject = this.InstantiatePrefab(prefab, playbackSpeed, hideOutsideVision) //(GameObject prefab, Single playbackSpeed, Boolean hideOutsideVision)

		    INSN_184B6842B:
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> _PrefabToInstanceQueue2 = this._PrefabToInstanceQueue

		    if (local5 >= _PrefabToInstanceQueue2)
                goto INSN_184B6848F
            endif
		    local5 += 2
		    local5 += local5

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    local5 += 1

		    INSN_184B6848F:
		      = local5.

		    if (local5 >= local5)
                goto INSN_184B685BA
            endif
		    System.Int32 0 = 0
		    local5. = local5

		    local5.Reinit()

		    System.Boolean boolean4 = local5.HasBool("P_Killer") //(String name)

		    if (boolean4 == False)
                goto INSN_184B6852B
            endif
		    System.Int64 local39 = 1

		    local5.SetBool("P_Killer", local39) //(String name, Boolean b)

		    INSN_184B6852B:

		    System.Boolean boolean5 = local5.HasFloat("seq Lifetime") //(String name)

		    if (boolean5 != False)
                goto INSN_184B68596
            endif

		    System.Boolean boolean6 = local5.HasFloat("seqG Lifetime") //(String name)

		    if (boolean6 == False)
                goto INSN_184B685B1
            endif
		    ulong local45 = 0

		    local5.SetFloat("seqG Lifetime", local45) //(String name, Single f)
		    local5 += 1

		    INSN_184B68596:
		    ulong local47 = 0

		    local5.SetFloat("seq Lifetime", local47) //(String name, Single f)

		    INSN_184B685B1:
		    local5 += 1

		    INSN_184B685BA:
		      = local5.

		    if (local5 >= boolean6)
                goto INSN_184B68615
            endif
		    local5 += 1
		    local5 += local5
		    local5. = local5
		      = local5.

		    .fadeFactor = playbackSpeed
		    local5 += 1

		    INSN_184B68615:
		    System.Collections.Generic.List`1<UnityEngine.TrailRenderer> _TrailRenderers = ProjectM.Sequencer.ParticlePool._TrailRenderers

		    _TrailRenderers.Clear()
		    System.Collections.Generic.List`1<UnityEngine.TrailRenderer> _TrailRenderers2 = ProjectM.Sequencer.ParticlePool._TrailRenderers

		    .GetComponentsInChildren<UnityEngine.TrailRenderer>(_TrailRenderers2) //(List`1 results)
		    System.Collections.Generic.List`1<UnityEngine.TrailRenderer> _TrailRenderers3 = ProjectM.Sequencer.ParticlePool._TrailRenderers

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean7 = .MoveNext()

		    if (boolean7 == False)
                goto INSN_184B686EC
            endif

		    local6.Clear()

		    INSN_184B686EC:

		    .Dispose()

		    if (local56 != 0)
                goto INSN_184B68804
            endif
		    System.Int64 local58 = 1

		    .SetActive(local58) //(Boolean value)

		    UnityEngine.GameObject gameObject2 = .InstantiatePrefab(local5, playbackSpeed, hideOutsideVision) //(GameObject prefab, Single playbackSpeed, Boolean hideOutsideVision)
		    return gameObject2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticlePool
	System.Void ReturnInstance(UnityEngine.GameObject instance)
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> _InstanceToPrefab = this._InstanceToPrefab
		ulong local3 = 0

		System.Int32 instanceID = instance.GetInstanceID()

		System.Boolean boolean = _InstanceToPrefab.TryGetValue(instanceID, local3) //(TKey key, TValue& value)

		if (boolean != False)
		    ulong local8 = 0

		    instance.SetActive(local8) //(Boolean value)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> _PrefabToInstanceQueue = this._PrefabToInstanceQueue

		    System.Boolean boolean2 = _PrefabToInstanceQueue.TryGetValue(local3, local3) //(TKey key, TValue& value)

		    if (boolean2 == False)
		        System.Collections.Generic.Queue`1<System.Int32> queue = new System.Collections.Generic.Queue`1<System.Int32>()

		        queue..ctor()
		        System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> _PrefabToInstanceQueue2 = this._PrefabToInstanceQueue
		        throw new System.NullReferenceException()
		    endif
            

		    System.Int32 instanceID2 = instance.GetInstanceID()

		    local3.Enqueue(instanceID2) //(T item)
		    return
		endif
        

		UnityEngine.Object.Destroy(instance) //(Object obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticlePool
	System.Void WarmupPrefab(UnityEngine.GameObject prefab, System.Boolean& prefabAlreadyWarmedUp)

		System.Int32 instanceID = prefab.GetInstanceID()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> _PrefabToInstanceQueue = this._PrefabToInstanceQueue

		System.Boolean boolean = _PrefabToInstanceQueue.TryGetValue()

		if (boolean != False)

		    if ( > 0)
		        return
		    endif
            

		    UnityEngine.GameObject gameObject = this.InstantiatePrefab(prefab, 1, True) //(GameObject prefab, Single playbackSpeed, Boolean hideOutsideVision)

		    this.ReturnInstance(gameObject) //(GameObject instance)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticlePool
	UnityEngine.GameObject InstantiatePrefab(UnityEngine.GameObject prefab, System.Single playbackSpeed, System.Boolean hideOutsideVision)
		. = 18446744073709551614

		if (constant1 == 0)
		endif
        
		ulong local4 = 0
		ulong local5 = 0
		UnityEngine.Transform parent = this.Parent

		UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(prefab, parent) //(T original, Transform parent)

		System.Boolean boolean = gameObject.TryGetComponent<ProjectM.ParticleSettings>(local4) //(T& component)

		if (boolean != False)
            goto INSN_184B68A87
        endif

		ProjectM.ParticleSettings particleSettings = gameObject.AddComponent<ProjectM.ParticleSettings>()

		System.Boolean boolean2 = particleSettings.EnsureChildrenExist()

		INSN_184B68A87:

		ProjectM.Sequencer.ParticlePool.ValidateParticleSettings(particleSettings) //(ParticleSettings particleSettings)
		ProjectM.ParticleSettings/DecalSetting[] decalProjectors = particleSettings.DecalProjectors
		System.Int32 length = decalProjectors.Length

		if (local4 >= length)
            goto INSN_184B68B33
        endif
		ProjectM.ParticleSettings/DecalSetting local15 = decalProjectors[local4]
		  = local15.
		local4. = local15
		local4 += 1

		INSN_184B68B33:
		ProjectM.ParticleSettings/ParticleSetting[] particleSystems = particleSettings.ParticleSystems
		System.Int32 length2 = particleSystems.Length

		if (local4 >= length2)
            goto INSN_184B68BF2
        endif
		local4 += 2
		local4 += local4

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.Boolean isPlaying = .isPlaying

		if (isPlaying == False)
            goto INSN_184B68BE9
        endif
		ulong local27 = 0
		System.Int64 local28 = 1

		.Stop(local28, local27) //(Boolean withChildren, ParticleSystemStopBehavior stopBehavior)

		INSN_184B68BE9:
		local4 += 1

		INSN_184B68BF2:

		if ( == local4)
            goto INSN_184B68D22
        endif
		System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers = ProjectM.Sequencer.ParticlePool._Renderers

		_Renderers.Clear()
		System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers2 = ProjectM.Sequencer.ParticlePool._Renderers

		gameObject.GetComponentsInChildren<UnityEngine.Renderer>(_Renderers2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers3 = ProjectM.Sequencer.ParticlePool._Renderers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_184B68CE1
        endif

		[instruction error - managed method being called is null]

		INSN_184B68CE1:

		.Dispose()

		if (local37 != 0)
            goto INSN_184B68E14
        endif

		INSN_184B68D22:

		System.Int32 instanceID = gameObject.GetInstanceID()
		throw new System.NullReferenceException()

		System.Int32 instanceID2 = gameObject.GetInstanceID()

		System.Int32 instanceID3 = .GetInstanceID()
		throw new System.NullReferenceException()
		return gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticlePool
	static System.Void ValidateParticleSettings(ProjectM.ParticleSettings particleSettings)
		ProjectM.ParticleSettings/ParticleSetting[] particleSystems = particleSettings.ParticleSystems
		ulong local3 = 0
		System.Int32 1 = 1
		System.Int32 length = particleSystems.Length

		if (local3 < length)
		    local3 += 2
		    local3 += local3

		    System.Boolean boolean = UnityEngine.Object.op_Equality()
		    local3 += 1
		endif
        
		ProjectM.ParticleSettings/DecalSetting[] decalProjectors = particleSettings.DecalProjectors
		System.Int32 length2 = decalProjectors.Length

		if (local3 >= length2)
            goto INSN_184B69154
        endif
		local3 += 1
		ProjectM.ParticleSettings/DecalSetting local10 = decalProjectors[local3]

		System.Boolean boolean2 = UnityEngine.Object.op_Equality()
		local3 += 1

		INSN_184B69154:
		ProjectM.ParticleSettings/VisualEffectSetting[] visualEffects = particleSettings.VisualEffects
		System.Int32 length3 = visualEffects.Length

		if (local3 >= length3)
            goto INSN_184B691C0
        endif
		System.Int32 0 = 0
		ProjectM.ParticleSettings/VisualEffectSetting visualEffectSetting = visualEffects[]

		System.Boolean boolean3 = UnityEngine.Object.op_Equality()
		local3 += 1

		INSN_184B691C0:

		if (1 == 0)
            goto INSN_184B69216
        endif

		System.Boolean boolean4 = particleSettings.EnsureChildrenExist()

		UnityEngine.GameObject gameObject = particleSettings.gameObject

		System.String string = System.String.Format("ParticleSettings had a null element in prefab: {0}", gameObject) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_184B69216:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticlePool
	System.Void Clear()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> _PrefabToInstanceQueue = this._PrefabToInstanceQueue

		System.Collections.Generic.Dictionary`2/KeyCollection<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> keys = _PrefabToInstanceQueue.Keys

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>> _PrefabToInstanceQueue2 = this._PrefabToInstanceQueue

		    System.Collections.Generic.Queue`1<System.Int32> item = _PrefabToInstanceQueue2.Item

		    if ( > 0)

		        System.Int32 int32 = item.Dequeue()
		        System.Collections.Generic.Dictionary`2<System.Int32,UnityEngine.GameObject> _InstanceIdToGameObject = this._InstanceIdToGameObject

		        UnityEngine.GameObject item2 = _InstanceIdToGameObject.Item

		        UnityEngine.Object.Destroy(item2) //(Object obj)
		    endwhile
            
		    goto INSN_184B680A8
            

		    .Dispose()

		    if (local15 != 0)
                goto INSN_184B680B3
            endif

		    .Clear()

		    .Clear()

		    .Clear()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184B680A8:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184B680B3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticlePool
	static System.Void .cctor()

		System.Int32 int32 = UnityEngine.Shader.PropertyToID("_HideOutsideVision") //(String name)
		ProjectM.Sequencer.ParticlePool.OutsideVision = int32
		. = 1
		System.Collections.Generic.List`1<UnityEngine.Renderer> list = new System.Collections.Generic.List`1<UnityEngine.Renderer>()

		list..ctor()
		 += 8
		ProjectM.Sequencer.ParticlePool.OutsideVision = list
		System.Collections.Generic.List`1<UnityEngine.TrailRenderer> list2 = new System.Collections.Generic.List`1<UnityEngine.TrailRenderer>()

		list2..ctor()
		 += 16
		ProjectM.Sequencer.ParticlePool.OutsideVision = list2



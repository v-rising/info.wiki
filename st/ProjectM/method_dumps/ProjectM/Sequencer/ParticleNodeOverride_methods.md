Type: ParticleNodeOverride


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleNodeOverride
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleNodeOverride
	System.Void AddGameObjectReferences(System.Collections.Generic.List`1<UnityEngine.GameObject> references)
		UnityEngine.ParticleSystem particleSystem = this.ParticleSystem
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(particleSystem, local4) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.ParticleSystem particleSystem2 = this.ParticleSystem

		    UnityEngine.GameObject gameObject = particleSystem2.gameObject

		    references.Add(gameObject) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleNodeOverride
	static ProjectM.Sequencer.ParticleNodeOverride CreateNew(System.String nodeGuid)
		ProjectM.Sequencer.ParticleNodeOverride particleNodeOverride = new ProjectM.Sequencer.ParticleNodeOverride()

		particleNodeOverride..ctor()
		particleNodeOverride.NodeGuid = nodeGuid
		particleNodeOverride.Scale_Override.z = local4
		particleNodeOverride.UseOverride = False
		particleNodeOverride.UseScale_Override = False
		particleNodeOverride.Duration_Override = 1

		particleNodeOverride.SetCurrentVersion()
		return particleNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleNodeOverride
	static ProjectM.Sequencer.ParticleNodeOverride CreateDefault()
		System.String empty = System.String.Empty
		ProjectM.Sequencer.ParticleNodeOverride particleNodeOverride = new ProjectM.Sequencer.ParticleNodeOverride()

		particleNodeOverride..ctor()
		particleNodeOverride.NodeGuid = empty
		particleNodeOverride.Scale_Override.z = local4
		particleNodeOverride.UseOverride = False
		particleNodeOverride.UseScale_Override = False
		particleNodeOverride.Duration_Override = 1

		particleNodeOverride.SetCurrentVersion()
		return particleNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleNodeOverride
	System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter> GetVFXParametersAsSequenceEditorVisualEffects()
		ulong local1 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_VisualEffectParameter>()

		list..ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters = this.VisualEffectParameters
		ulong local4 = 0

		while (local4 < )
		    ulong local5 = 0
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters2 = this.VisualEffectParameters
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters3 = this.VisualEffectParameters
		    ulong local12 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = visualEffectParameters3._items
		    ulong local14 = 0
		    T t = _items[local4]
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters4 = this.VisualEffectParameters
		    ulong local17 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = visualEffectParameters4._items
		    T t2 = _items2[local4]

		    list.Add(local14) //(T item)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters5 = this.VisualEffectParameters
		    local4 += 1
		    local4 += 56
		endwhile
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleNodeOverride
	System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> GetVisualEffectData()
		ulong local1 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride>()

		list..ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters = this.VisualEffectParameters
		ulong local4 = 0

		while (local4 < )
		    ulong local5 = 0
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters2 = this.VisualEffectParameters
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters3 = this.VisualEffectParameters
		    ulong local12 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = visualEffectParameters3._items
		    ulong local14 = 0
		    T t = _items[local4]
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters4 = this.VisualEffectParameters
		    ulong local17 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters5 = this.VisualEffectParameters
		    T[] _items2 = visualEffectParameters4._items
		    T t2 = _items2[local4]
		    ulong local21 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items3 = visualEffectParameters5._items

		    list.Add(local14) //(T item)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters6 = this.VisualEffectParameters
		    local4 += 1
		    local4 += 56
		endwhile
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleNodeOverride
	System.Int32 GetDeterministicHash(UnityEngine.Object sourceAsset)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		if ( != local3)

		    if (this.ParticleSystem != local3)
		        System.String gUID = this.GUID

		        [instruction error - managed method being called is null]

		        if (local3 != 0)
		            UnityEngine.ParticleSystem particleSystem = this.ParticleSystem
		            ulong local8 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Inequality(particleSystem, local8) //(Object x, Object y)

		            if (boolean != False)
		                UnityEngine.ParticleSystem particleSystem2 = this.ParticleSystem

		                System.String string = System.String.Format("{0} has missing override GUID with mapped asset {1}, has this asset not been patched? Try manually patching this asset!", sourceAsset, particleSystem2) //(String format, Object arg0, Object arg1)

		                UnityEngine.Debug.LogError(string, sourceAsset) //(Object message, Object context)
		                ulong local14 = 0
		                return local14
		            endif
                    

		            System.Type type = base.GetType()

		            System.String fullName = type.FullName

		            System.Int32 hashCode = fullName.GetHashCode()

		            ..ctor(hashCode) //(Int32 seed)
		            System.String gUID2 = this.GUID

		            System.Int32 hashFromObjectIfNotNull = base.GetHashFromObjectIfNotNull(gUID2) //(Object obj)
		            System.Boolean useOverride = this.UseOverride
		            ulong local24 = 0

		            System.Int32 int32 = .Generate(local24, hashFromObjectIfNotNull, useOverride) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		            System.Single single = this.Scale_Override.z
		            System.Int64 local31 = constant31 * 0x9B13B92D
		              = local27 * local29
		            System.Int64 local32 =  * 0x86068063
		            local31 += local32
		            local31 += 3612677113
		            local31 += local31
		            System.Boolean useScale_Override = this.UseScale_Override

		            System.Int32 int322 = .Generate(int32, local31, useScale_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)

		            System.Int32 hashCode2 = .GetHashCode()
		            System.Boolean useDuration_Override = this.UseDuration_Override

		            System.Int32 int323 = .Generate(int322, hashCode2, useDuration_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		            int322 = int323
		            System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters = this.VisualEffectParameters

		            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		            T current = enumerator.current
		              = enumerator.
		              = enumerator.

		            System.Boolean boolean2 = .MoveNext()

		            if (boolean2 == False)
                        goto INSN_184B678EB
                    endif

		            System.Int32 hashCode3 = .GetHashCode()

		            System.Int32 int324 = .Generate(int322, hashCode3, local3) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		            int322 = int324

		            INSN_184B678EB:

		            .Dispose()

		            if (local48 != 0)
                        goto INSN_184B6792D
                    endif
		            throw new System.NullReferenceException()

		            INSN_184B6792D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleNodeOverride
	System.Void .ctor()

		base..ctor()
		return



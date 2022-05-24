Type: CharacterHUDEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDEntry
	System.Collections.Generic.List`1<UnityEngine.GameObject> get_HealthChunks()
		System.Collections.Generic.List`1<UnityEngine.GameObject> _HealthChunks = this._HealthChunks
		return _HealthChunks



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDEntry
	System.Collections.Generic.List`1<UnityEngine.GameObject> get_EnergyChunks()
		System.Collections.Generic.List`1<UnityEngine.GameObject> _EnergyChunks = this._EnergyChunks
		return _EnergyChunks



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDEntry
	System.Single get_OffsetY()
		System.Single OffsetY = this.<OffsetY>k__BackingField
		return OffsetY



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDEntry
	System.Void set_OffsetY(System.Single value)
		this.<OffsetY>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDEntry
	System.Void SetupChunks(System.Collections.Generic.List`1<UnityEngine.GameObject> chunkList, System.Single maxValue, System.Single valuePerChunk)
		ulong local4 = 0

		if (chunkList != 0)
		    System.Int32 _size = chunkList._size

		    if (_size != 0)
		        ulong local6 = 0

		        if (_size == 0)
		            ulong local7 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        endif
                
		        T[] _items = chunkList._items
		        T local9 = _items[0]

		        UnityEngine.Transform transform = local9.transform

		        UnityEngine.Transform parent = transform.parent

		        if (parent == 0)
                    goto INSN_180EE5407
                endif

		        UnityEngine.Rect rect = .rect

		        [instruction error - managed method being called is null]
		        ulong local18 = 0

		        if (local4 <= 0)
                    goto INSN_180EE5395
                endif
		        System.Int32 _size2 = chunkList._size

		        if (_size2 != 0)
                    goto INSN_180EE5229
                endif
		        ulong local20 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Int32 _size3 = chunkList._size

		        INSN_180EE5229:
		        T[] _items2 = chunkList._items
		        T local23 = _items2[0]

		        if (_size3 != 0)
                    goto INSN_180EE5240
                endif
		        ulong local24 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items3 = chunkList._items

		        INSN_180EE5240:
		        T local26 = _items3[0]

		        UnityEngine.Transform transform2 = local26.transform

		        UnityEngine.Transform parent2 = transform2.parent

		        UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>()

		        chunkList.Add(gameObject) //(T item)

		        UnityEngine.Transform transform3 = gameObject.transform

		        UnityEngine.Vector3 localPosition = .localPosition
		        System.Single single = localPosition.z

		        UnityEngine.Transform transform4 = single.transform

		        transform4.set_localPosition()

		        StunShared.UI.UIHelper.SetActive()
		        local6 += 1

		        INSN_180EE5395:

		        while (local4 < )
		            ulong local43 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items4 = chunkList._items
		             local47 = _items4[local6]

		            StunShared.UI.UIHelper.SetActive()
		            local4 += 1
		            local6 += 8
		        endwhile
                
		    endif
            
		    return

		    INSN_180EE5407:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDEntry
	System.Void .ctor()
		System.Collections.Generic.List`1<UnityEngine.GameObject> list = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		list..ctor()
		this._HealthChunks = list
		System.Collections.Generic.List`1<UnityEngine.GameObject> list2 = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		list2..ctor()
		this._EnergyChunks = list2

		base..ctor()
		return



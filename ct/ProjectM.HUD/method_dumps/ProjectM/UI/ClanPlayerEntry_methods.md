Type: ClanPlayerEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanPlayerEntry
	System.Collections.Generic.List`1<UnityEngine.GameObject> get_HealthChunks()
		System.Collections.Generic.List`1<UnityEngine.GameObject> _HealthChunks = this._HealthChunks
		return _HealthChunks



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanPlayerEntry
	static System.Void RefreshData(ProjectM.UI.ClanPlayerEntry entry, ProjectM.UI.ClanPlayerEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanPlayerEntry,ProjectM.UI.ClanPlayerEntry/Data> parent, System.Boolean showPanel)
		LocalizedText name = entry.Name

		name.ForceSet()
		ProjectM.UI.CharacterHUDSettings characterHUDSettings = entry.CharacterHUDSettings
		System.Collections.Generic.List`1<ProjectM.UI.CharacterHUDSettings/TeamHUDSetting> teamHUDSettings = characterHUDSettings.TeamHUDSettings

		if ( <= 0)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = teamHUDSettings._items
		UnityEngine.UI.Image healthImage = entry.HealthImage
		T local13 = _items[2]
		T local14 = _items[0]
		T local15 = _items[6]
		T local16 = _items[4]
		System.Single healthFill = data.HealthFill

		StunShared.UI.UIHelper.SetFillAmount(healthImage, healthFill) //(Image image, Single fillAmount)
		System.Single recoveryFill = data.RecoveryFill
		UnityEngine.UI.Image recoveryImage = entry.RecoveryImage

		StunShared.UI.UIHelper.SetFillAmount(recoveryImage, recoveryFill) //(Image image, Single fillAmount)
		System.Single recentDamageTakenFill = data.RecentDamageTakenFill
		UnityEngine.UI.Image healthRecentDamageTakenImage = entry.HealthRecentDamageTakenImage

		StunShared.UI.UIHelper.SetFillAmount(healthRecentDamageTakenImage, recentDamageTakenFill) //(Image image, Single fillAmount)
		UnityEngine.UI.Image healthImage2 = entry.HealthImage

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		System.Int32 local28 = color32.rgba

		StunShared.UI.UIHelper.SetColor()
		UnityEngine.UI.Image healthFrameImage = entry.HealthFrameImage

		UnityEngine.Color32 color322 = UnityEngine.Color32.op_Implicit()
		System.Int32 local33 = color322.rgba

		StunShared.UI.UIHelper.SetColor()
		UnityEngine.UI.Image healthRecentDamageTakenImage2 = entry.HealthRecentDamageTakenImage

		UnityEngine.Color32 color323 = UnityEngine.Color32.op_Implicit()
		System.Int32 local38 = color323.rgba

		StunShared.UI.UIHelper.SetColor()
		System.Single maxHealth = data.MaxHealth
		System.Collections.Generic.List`1<UnityEngine.GameObject> _HealthChunks = entry._HealthChunks

		entry.SetupChunks(_HealthChunks, maxHealth, 20) //(List`1 chunkList, Single maxValue, Single valuePerChunk)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanPlayerEntry
	System.Void UpdateHealth(ProjectM.UI.ClanPlayerEntry/Data data, ProjectM.UI.CharacterHUDSettings/TeamHUDSetting settings)
		  = data.
		UnityEngine.UI.Image healthImage = this.HealthImage
		System.Single healthFill = data.HealthFill

		StunShared.UI.UIHelper.SetFillAmount(healthImage, healthFill) //(Image image, Single fillAmount)
		  = data.
		UnityEngine.UI.Image recoveryImage = this.RecoveryImage
		System.Single recoveryFill = data.RecoveryFill

		StunShared.UI.UIHelper.SetFillAmount(recoveryImage, recoveryFill) //(Image image, Single fillAmount)
		  = data.
		UnityEngine.UI.Image healthRecentDamageTakenImage = this.HealthRecentDamageTakenImage
		System.Single recentDamageTakenFill = data.RecentDamageTakenFill

		StunShared.UI.UIHelper.SetFillAmount(healthRecentDamageTakenImage, recentDamageTakenFill) //(Image image, Single fillAmount)
		UnityEngine.UI.Image healthImage2 = this.HealthImage

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		System.Int32 local19 = color32.rgba

		StunShared.UI.UIHelper.SetColor()
		UnityEngine.UI.Image healthFrameImage = this.HealthFrameImage

		UnityEngine.Color32 color322 = UnityEngine.Color32.op_Implicit()
		System.Int32 local27 = color322.rgba

		StunShared.UI.UIHelper.SetColor()
		UnityEngine.UI.Image healthRecentDamageTakenImage2 = this.HealthRecentDamageTakenImage

		UnityEngine.Color32 color323 = UnityEngine.Color32.op_Implicit()
		System.Int32 local34 = color323.rgba

		StunShared.UI.UIHelper.SetColor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanPlayerEntry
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
                    goto INSN_1829A2897
                endif

		        UnityEngine.Rect rect = .rect

		        [instruction error - managed method being called is null]
		        ulong local18 = 0

		        if (local4 <= 0)
                    goto INSN_1829A2825
                endif
		        System.Int32 _size2 = chunkList._size

		        if (_size2 != 0)
                    goto INSN_1829A26B9
                endif
		        ulong local20 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Int32 _size3 = chunkList._size

		        INSN_1829A26B9:
		        T[] _items2 = chunkList._items
		        T local23 = _items2[0]

		        if (_size3 != 0)
                    goto INSN_1829A26D0
                endif
		        ulong local24 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items3 = chunkList._items

		        INSN_1829A26D0:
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

		        INSN_1829A2825:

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

		    INSN_1829A2897:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanPlayerEntry
	System.Void .ctor()
		System.Collections.Generic.List`1<UnityEngine.GameObject> list = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		list..ctor()
		this._HealthChunks = list

		base..ctor()
		return



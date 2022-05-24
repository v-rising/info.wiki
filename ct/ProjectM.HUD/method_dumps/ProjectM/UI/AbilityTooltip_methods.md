Type: AbilityTooltip


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityTooltip
	System.Void InitializeTooltip(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem)
		this._EntityManager = entityManager
		this._GameDataSystem = gameDataSystem
		this._PrefabCollectionSystem = prefabCollectionSystem
		ulong local4 = 0
		this._AbilityStatsData = local4
		System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.UI.AbilityStatsType,System.Single>> list = new System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.UI.AbilityStatsType,System.Single>>()

		list..ctor()
		this._AbilityStatsData = list

		UnityEngine.GameObject gameObject = base.gameObject

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Transform parent = transform.parent
		ulong local13 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local13) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Transform parent2 = transform.parent
		endif
        

		UnityEngine.RectTransform component = transform.GetComponent<UnityEngine.RectTransform>()
		this._CanvasRect = component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityTooltip
	UnityEngine.RectTransform FindMainParent(UnityEngine.GameObject gameObject)

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Transform parent = transform.parent
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local7) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Transform parent2 = transform.parent
		endif
        

		UnityEngine.RectTransform component = transform.GetComponent<UnityEngine.RectTransform>()
		return component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityTooltip
	System.Boolean SetTooltip(UnityEngine.Vector3 position, ProjectM.PrefabGUID abilityGuid, ProjectM.UI.AbilityTooltip/TooltipPivot tooltipPivot, System.Nullable`1<UnityEngine.Vector2> offset, System.Boolean isAi)
		System.Int32 local6 = tooltipPivot.value__
		System.Int32 local7 = abilityGuid.GuidHash
		ulong local8 = 0
		ulong local9 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.Entity item = .Item
		ulong local13 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item == 0)

		    if (local6 != 0)

		        if (local6 != 0)

		            if (local6 != 0)

		                if (local6 == 1)
		                else
		                else
		                endif
                        

		                UnityEngine.GameObject gameObject = base.gameObject
		                System.Int64 local19 = 1

		                StunShared.UI.UIHelper.SetActive(gameObject, local19) //(GameObject gameObject, Boolean isActive)
		                ulong local20 = 0

		                UnityEngine.RectTransform rect = base.Rect

		                rect.pivot = local20
		                  = rect.

		                UnityEngine.RectTransform rect2 = base.Rect
		                System.Single single = position.z

		                rect2.set_position()
		                System.Int64 local27 = 4
		                UnityEngine.Vector3[] local28 = new UnityEngine.Vector3[4]

		                UnityEngine.RectTransform rect3 = base.Rect

		                rect3.GetWorldCorners(local28) //(Vector3[] fourCornersArray)

		                UnityEngine.Vector2 value = rect3.Value

		                UnityEngine.Vector2 value2 = rect3.Value

		                UnityEngine.RectTransform rect4 = base.Rect

		                UnityEngine.Vector3 position = .position
		                System.Single single2 = position.z

		                System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		                if (boolean == False)
                            goto INSN_18254ED31
                        endif
		                ulong local44 = 0

		                UnityEngine.RectTransform rect5 = base.Rect

		                rect5.position = local44

		                INSN_18254ED31:

		                ProjectM.AbilityTooltipData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>()
		                UnityEngine.UI.Image icon = this.Icon
		                UnityEngine.Sprite icon2 = componentData.Icon

		                icon.sprite = icon2
		                LocalizedText name = this.Name

		                if (position != 0)
                            goto INSN_18254EDAC
                        endif
		                StunLocalization.LocalizationKey name2 = componentData.Name

		                name.Set(name2) //(LocalizationKey localizationKey)

		                INSN_18254EDAC:

		                System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		                name.ForceSet(debugName) //(String text)

		                Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupStartAbilitiesBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupStartAbilitiesBuffer>()

		                System.Int32 length = .Length

		                if (length <= 0)
                            goto INSN_18254EE1A
                        endif
		                ulong local59 = 0

		                ProjectM.AbilityGroupStartAbilitiesBuffer item2 = .Item
		                ProjectM.PrefabGUID local61 = item2.PrefabGUID

		                INSN_18254EE1A:

		                if (position != 0)
                            goto INSN_18254EE75
                        endif
		                LocalizedText desc = this.Desc

		                StunLocalization.LocalizedString localizedString = .Build()
		                ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		                desc.Set()

		                INSN_18254EE75:
		                ulong local67 = 0

		                System.Int32 length2 = desc.Length

		                if (length2 <= 0)
                            goto INSN_18254F0EE
                        endif
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = _PrefabCollectionSystem2._PrefabGuidToEntityMap

		                ProjectM.AbilityGroupStartAbilitiesBuffer item3 = desc.Item
		                ProjectM.PrefabGUID local72 = item3.PrefabGUID

		                System.Boolean boolean2 = .TryGetValue()

		                System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName()

		                System.String string = System.String.Concat("", debugName2, "
                        ") //(String str0, String str1, String str2)

		                System.String string2 = System.String.Concat(string, "->
                        ") //(String str0, String str1)

		                System.Boolean boolean3 = EntityManagerExtensions.TryGetBuffer<ProjectM.AbilitySpawnPrefabOnStartCast>()

		                if (boolean3 == False)
                            goto INSN_18254EFE9
                        endif
		                ulong local81 = 0

		                System.Int32 length3 = string.Length

		                if (length3 <= 0)
                            goto INSN_18254EFE9
                        endif
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = this._PrefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap3 = _PrefabCollectionSystem3._PrefabGuidToEntityMap

		                ProjectM.AbilitySpawnPrefabOnStartCast item4 = string.Item
		                ProjectM.PrefabGUID local86 = item4.SpawnPrefab

		                System.Boolean boolean4 = .TryGetValue()

		                System.String debugName3 = UnsafeEntityManagerUtility.GetDebugName()

		                System.String string3 = System.String.Concat(string2, debugName3, "
                        ") //(String str0, String str1, String str2)
		                local81 += 1

		                System.Int32 length4 = string2.Length

		                INSN_18254EFE9:

		                System.Boolean boolean5 = EntityManagerExtensions.TryGetBuffer<ProjectM.AbilitySpawnPrefabOnCast>()

		                if (boolean5 == False)
                            goto INSN_18254F0D2
                        endif
		                ulong local94 = 0

		                System.Int32 length5 = string2.Length

		                if (length5 <= 0)
                            goto INSN_18254F0D2
                        endif
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem4 = this._PrefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap4 = _PrefabCollectionSystem4._PrefabGuidToEntityMap

		                T item5 = string2.Item

		                System.Boolean boolean6 = .TryGetValue()

		                System.String debugName4 = UnsafeEntityManagerUtility.GetDebugName()

		                System.String string4 = System.String.Concat(string3, debugName4, "
                        ") //(String str0, String str1, String str2)
		                local94 += 1

		                System.Int32 length6 = string3.Length

		                INSN_18254F0D2:
		                local67 += 1

		                System.Int32 length7 = string3.Length

		                INSN_18254F0EE:
		                LocalizedText desc2 = this.Desc

		                desc2.ForceSet(string4) //(String text)
		                ulong local109 = 0
		                  = local67.

		                if (desc2 == 0)
                            goto INSN_18254F185
                        endif

		                if (desc2 == 0)
                            goto INSN_18254F16F
                        endif

		                if (desc2 == 0)
                            goto INSN_18254F159
                        endif

		                if (desc2 == 0)
                            goto INSN_18254F143
                        endif

		                if (desc2 != 1)
                            goto INSN_18254F1AB
                        endif
		                LocalizedText type = this.Type

		                INSN_18254F143:
		                LocalizedText type2 = this.Type

		                INSN_18254F159:
		                LocalizedText type3 = this.Type

		                INSN_18254F16F:
		                LocalizedText type4 = this.Type

		                INSN_18254F185:
		                LocalizedText type5 = this.Type
		                StunLocalization.LocalizationKey lKey_Dash = this.LKey_Dash
		                ulong local120 = 0

		                type5.Set(lKey_Dash) //(LocalizationKey localizationKey)

		                INSN_18254F1AB:
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem5 = this._PrefabCollectionSystem
		                this._UsedValueEntries = local109
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap5 = _PrefabCollectionSystem5._PrefabGuidToEntityMap
		                System.Int32 local123 = local61.GuidHash

		                System.Boolean boolean7 = .TryGetValue(local123, local120) //(TKey key, TValue& item)

		                if (boolean7 == False)
                            goto INSN_18254F2CE
                        endif

		                System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityCooldownData>()

		                if (boolean8 == False)
                            goto INSN_18254F237
                        endif
		                StunLocalization.LocalizationKey lKey_CooldownValue = this.LKey_CooldownValue
		                System.Int64 local127 = 2

		                this.SetAbilityData(lKey_CooldownValue, local120, local127) //(LocalizationKey key, Single value, Int32 decimals)

		                INSN_18254F237:

		                System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityCastTimeData>()

		                if (boolean9 == False)
                            goto INSN_18254F284
                        endif
		                StunLocalization.LocalizationKey lKey_CastTimeValue = this.LKey_CastTimeValue
		                System.Int64 local130 = 2

		                this.SetAbilityData(lKey_CastTimeValue, local120, local130) //(LocalizationKey key, Single value, Int32 decimals)

		                INSN_18254F284:

		                System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityChargesData>()

		                if (boolean10 == False)
                            goto INSN_18254F2CE
                        endif
		                StunLocalization.LocalizationKey lKey_ChargesValue = this.LKey_ChargesValue
		                ulong local133 = 0

		                this.SetAbilityData(lKey_ChargesValue, local120, local133) //(LocalizationKey key, Single value, Int32 decimals)

		                INSN_18254F2CE:
		                System.Collections.Generic.List`1<ProjectM.UI.TooltipAbilityDataEntry> tooltipAbilityDataEntryList = this.TooltipAbilityDataEntryList
		                System.Int32 _UsedValueEntries = this._UsedValueEntries

		                while (_UsedValueEntries < )
		                    ulong local136 = 0

		                    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                    T[] _items = tooltipAbilityDataEntryList._items

		                    StunShared.UI.UIHelper.SetActive<ProjectM.UI.TooltipAbilityDataEntry>()
		                    System.Collections.Generic.List`1<ProjectM.UI.TooltipAbilityDataEntry> tooltipAbilityDataEntryList2 = this.TooltipAbilityDataEntryList
		                    _UsedValueEntries += 1
		                    local94 += 8
		                endwhile
                        

		                UnityEngine.RectTransform rect6 = base.Rect

		                UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(rect6) //(RectTransform layoutRoot)
		                System.Int64 local143 = 1
		                return local143
		            endif
                    

		            UnityEngine.GameObject gameObject2 = base.gameObject
		            ulong local147 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject2, local147) //(GameObject gameObject, Boolean isActive)
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityTooltip
	System.Void SetAbilityData(StunLocalization.LocalizationKey key, System.Single value, System.Int32 decimals)
		ulong local4 = 0

		System.Double double = System.Math.Round(local4, decimals) //(Double value, Int32 digits)
		System.Collections.Generic.List`1<ProjectM.UI.TooltipAbilityDataEntry> tooltipAbilityDataEntryList = this.TooltipAbilityDataEntryList
		System.Int32 _UsedValueEntries = this._UsedValueEntries
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = tooltipAbilityDataEntryList._items
		T t = _items[_UsedValueEntries]

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.TooltipAbilityDataEntry>()
		System.Collections.Generic.List`1<ProjectM.UI.TooltipAbilityDataEntry> tooltipAbilityDataEntryList2 = this.TooltipAbilityDataEntryList
		System.Int32 _UsedValueEntries2 = this._UsedValueEntries
		ulong local15 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = tooltipAbilityDataEntryList2._items
		T t2 = _items2[_UsedValueEntries2]
		  = .

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.TooltipAbilityDataEntry>()
		T local21 = _items2[0]
		T local22 = _items2[2]

		[instruction error - managed method being called is null]

		tooltipAbilityDataEntryList2.Set()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityTooltip
	System.Void SetTooltipPosition(UnityEngine.Vector3 position, System.Nullable`1<UnityEngine.Vector2> offset)
		ulong local3 = 0

		UnityEngine.RectTransform rect = base.Rect

		rect.position = local3
		UnityEngine.Vector3[] local7 = new UnityEngine.Vector3[4]

		UnityEngine.RectTransform rect2 = base.Rect

		rect2.GetWorldCorners(local7) //(Vector3[] fourCornersArray)

		if ( != 0)

		    UnityEngine.Vector2 value = offset.Value

		    UnityEngine.Vector2 value2 = offset.Value
		endif
        

		UnityEngine.RectTransform rect3 = base.Rect

		UnityEngine.Vector3 position = this.position

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		if (boolean == False)
            goto INSN_18254E8C7
        endif
		ulong local22 = 0

		UnityEngine.RectTransform rect4 = base.Rect

		rect4.position = local22

		INSN_18254E8C7:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityTooltip
	System.String GetDataText(System.Collections.Generic.KeyValuePair`2<ProjectM.UI.AbilityStatsType,System.Single> keyValuePair)
		ulong local2 = 0
		ulong local3 = 0

		if (keyValuePair == 0)
		else

		    if (keyValuePair == 1)
		    else
		    endif
            
		    StunLocalization.LocalizedKeyValue[] local6 = new StunLocalization.LocalizedKeyValue[1]

		    System.String string = .ToString("N0") //(String format)

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    local6[0] = constant20
		    local6[0] = local13
		    local6[0] = local14
		    local6[0] = local15

		    System.Boolean boolean = .Set(local2, local6) //(LocalizationKey key, LocalizedKeyValue[] values)
		    return local2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityTooltip
	StunLocalization.LocalizationKey GetLoclizationKey(ProjectM.UI.AbilityStatsType key)

		if (il2cppMethodInfo == 0)
		      = key.
		    this. = 
		    return this
		endif
        

		if (il2cppMethodInfo != 1)
            goto INSN_18254E393
        endif
		  = key.
		this. = 
		return this

		INSN_18254E393:
		ulong local2 = 0
		this. = local2
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityTooltip
	System.Void DisableTooltip()

		UnityEngine.GameObject gameObject = base.gameObject
		ulong local4 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local4) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityTooltip
	System.Void .ctor()

		base..ctor()
		return



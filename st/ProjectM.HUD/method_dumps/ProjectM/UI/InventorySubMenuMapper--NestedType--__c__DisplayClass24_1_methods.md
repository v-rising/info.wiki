Type: <>c__DisplayClass24_1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_1
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_1
	System.Void <OnUpdate>b__1(Unity.Entities.Entity entity, ProjectM.Controller& controller, ProjectM.Network.LocalUser& localUser)
		ulong local4 = 0

		System.Boolean boolean = controller.TryGetSyncedEntity(local4) //(Entity& entity)

		if (boolean != False)
		    ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals1 = this.CS$<>8__locals1
		    ProjectM.UI.InventorySubMenuMapper <>4__this = cS$<>8__locals1.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = <>4__this.Exists(local4) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals12 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this2 = cS$<>8__locals12.<>4__this
		        ulong local15 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        ProjectM.Equipment componentData = <>4__this2.GetComponentData<ProjectM.Equipment>(local15) //(Entity entity)
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals13 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this3 = cS$<>8__locals13.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals14 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this4 = cS$<>8__locals14.<>4__this
		        ProjectM.UI.InventorySubMenu menu = this.menu
		        UnityEngine.Sprite sprite_Chest = menu.Sprite_Chest

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals15 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this5 = cS$<>8__locals15.<>4__this

		        Unity.Entities.EntityManager entityManager4 = <>4__this5.EntityManager
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals16 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this6 = cS$<>8__locals16.<>4__this
		        ProjectM.UI.InventorySubMenu menu2 = this.menu
		        UnityEngine.Sprite sprite_Legs = menu2.Sprite_Legs

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals17 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this7 = cS$<>8__locals17.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this7.EntityManager
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals18 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this8 = cS$<>8__locals18.<>4__this
		        ProjectM.UI.InventorySubMenu menu3 = this.menu
		        UnityEngine.Sprite sprite_Feet = menu3.Sprite_Feet

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals19 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this9 = cS$<>8__locals19.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this9.EntityManager
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals110 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this10 = cS$<>8__locals110.<>4__this
		        ProjectM.UI.InventorySubMenu menu4 = this.menu
		        UnityEngine.Sprite sprite_Gloves = menu4.Sprite_Gloves

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_1
	System.Void <OnUpdate>b__2(Unity.Entities.Entity entity, ProjectM.Controller& controller, ProjectM.Network.LocalUser& localUser)

		System.Boolean boolean = controller.TryGetSyncedEntity()

		if (boolean != False)
		    ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals1 = this.CS$<>8__locals1
		    ProjectM.UI.InventorySubMenuMapper <>4__this = cS$<>8__locals1.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals12 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this2 = cS$<>8__locals12.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>()
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals13 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this3 = cS$<>8__locals13.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals14 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this4 = cS$<>8__locals14.<>4__this
		        ProjectM.UI.InventorySubMenu menu = this.menu
		        UnityEngine.Sprite sprite_Grimoire = menu.Sprite_Grimoire

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_1
	System.Void <OnUpdate>b__3(Unity.Entities.Entity entity, ProjectM.Controller& controller, ProjectM.Network.LocalUser& localUser)

		System.Boolean boolean = controller.TryGetSyncedEntity()

		if (boolean != False)
		    ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals1 = this.CS$<>8__locals1
		    ProjectM.UI.InventorySubMenuMapper <>4__this = cS$<>8__locals1.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals12 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this2 = cS$<>8__locals12.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>()
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals13 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this3 = cS$<>8__locals13.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals14 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this4 = cS$<>8__locals14.<>4__this
		        ProjectM.UI.InventorySubMenu menu = this.menu
		        UnityEngine.Sprite sprite_Cloak = menu.Sprite_Cloak

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_1
	System.Void <OnUpdate>b__4(Unity.Entities.Entity entity, ProjectM.Controller& controller, ProjectM.Network.LocalUser& localUser)

		System.Boolean boolean = controller.TryGetSyncedEntity()

		if (boolean != False)
		    ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals1 = this.CS$<>8__locals1
		    ProjectM.UI.InventorySubMenuMapper <>4__this = cS$<>8__locals1.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals12 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this2 = cS$<>8__locals12.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>()
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals13 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this3 = cS$<>8__locals13.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		        ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals14 = this.CS$<>8__locals1
		        ProjectM.UI.InventorySubMenuMapper <>4__this4 = cS$<>8__locals14.<>4__this
		        ProjectM.UI.InventorySubMenu menu = this.menu
		        UnityEngine.Sprite sprite_Head = menu.Sprite_Head

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_1
	System.Void <OnUpdate>b__5(Unity.Entities.Entity entity, ProjectM.Network.LocalControlled& localControlled, ProjectM.Health& health, ProjectM.UnitStats& unitStats, ProjectM.Equipment& equipment, ProjectM.Movement& movement, ProjectM.ResistanceData& resistanceData)
		ulong local8 = 0
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals1 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this = cS$<>8__locals1.<>4__this
		ProjectM.UI.InventorySubMenu menu = this.menu
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas = <>4__this._AttributeDatas
		ProjectM.UI.AttributeKeysSetting attributeKeys = menu.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys2 = menu.AttributeKeys

		System.String string = StunLocalization.Localization.Get()
		ulong local19 = 0

		System.Single fullLevel = attributeKeys2.GetFullLevel()
		ulong local24 = 0

		_AttributeDatas.Add(local24) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals12 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this2 = cS$<>8__locals12.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas2 = <>4__this2._AttributeDatas
		ProjectM.UI.InventorySubMenu menu2 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys3 = menu2.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys4 = menu2.AttributeKeys

		System.String string2 = StunLocalization.Localization.Get()
		ulong local36 = 0

		[instruction error - managed method being called is null]
		ulong local41 = 0

		_AttributeDatas2.Add(local41) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals13 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this3 = cS$<>8__locals13.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas3 = <>4__this3._AttributeDatas
		ProjectM.UI.InventorySubMenu menu3 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys5 = menu3.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys6 = menu3.AttributeKeys

		System.String string3 = StunLocalization.Localization.Get()
		ulong local53 = 0
		  = _AttributeDatas2.

		[instruction error - managed method being called is null]
		ulong local57 = 0

		_AttributeDatas3.Add(local57) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals14 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this4 = cS$<>8__locals14.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas4 = <>4__this4._AttributeDatas
		ProjectM.UI.InventorySubMenu menu4 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys7 = menu4.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys8 = menu4.AttributeKeys

		System.String string4 = StunLocalization.Localization.Get()
		ulong local69 = 0
		  = _AttributeDatas2.

		[instruction error - managed method being called is null]
		ulong local73 = 0

		_AttributeDatas4.Add(local73) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals15 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this5 = cS$<>8__locals15.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas5 = <>4__this5._AttributeDatas
		ProjectM.UI.InventorySubMenu menu5 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys9 = menu5.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys10 = menu5.AttributeKeys

		System.String string5 = StunLocalization.Localization.Get()
		ulong local85 = 0
		  = _AttributeDatas2.

		[instruction error - managed method being called is null]
		ulong local89 = 0

		_AttributeDatas5.Add(local89) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals16 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this6 = cS$<>8__locals16.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas6 = <>4__this6._AttributeDatas
		ProjectM.UI.InventorySubMenu menu6 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys11 = menu6.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys12 = menu6.AttributeKeys

		System.String string6 = StunLocalization.Localization.Get()
		ulong local101 = 0
		  = _AttributeDatas2.

		[instruction error - managed method being called is null]
		ulong local105 = 0

		_AttributeDatas6.Add(local105) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals17 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this7 = cS$<>8__locals17.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas7 = <>4__this7._AttributeDatas
		ProjectM.UI.InventorySubMenu menu7 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys13 = menu7.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys14 = menu7.AttributeKeys

		System.String string7 = StunLocalization.Localization.Get()
		ulong local117 = 0

		[instruction error - managed method being called is null]
		ulong local122 = 0

		_AttributeDatas7.Add(local122) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals18 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this8 = cS$<>8__locals18.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas8 = <>4__this8._AttributeDatas
		ProjectM.UI.InventorySubMenu menu8 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys15 = menu8.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys16 = menu8.AttributeKeys

		System.String string8 = StunLocalization.Localization.Get()
		ulong local134 = 0
		  = _AttributeDatas2.

		[instruction error - managed method being called is null]
		ulong local138 = 0

		_AttributeDatas8.Add(local138) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals19 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this9 = cS$<>8__locals19.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas9 = <>4__this9._AttributeDatas
		ProjectM.UI.InventorySubMenu menu9 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys17 = menu9.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys18 = menu9.AttributeKeys

		System.String string9 = StunLocalization.Localization.Get()
		ulong local150 = 0
		  = local150.

		[instruction error - managed method being called is null]
		ulong local154 = 0

		_AttributeDatas9.Add(local154) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals110 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this10 = cS$<>8__locals110.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas10 = <>4__this10._AttributeDatas
		ProjectM.UI.InventorySubMenu menu10 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys19 = menu10.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys20 = menu10.AttributeKeys

		System.String string10 = StunLocalization.Localization.Get()
		ulong local166 = 0

		_AttributeDatas10.Add()
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals111 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this11 = cS$<>8__locals111.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas11 = <>4__this11._AttributeDatas
		ProjectM.UI.InventorySubMenu menu11 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys21 = menu11.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys22 = menu11.AttributeKeys
		  = _AttributeDatas2.
		System.Int32 4 = 4

		System.String tooltip = ProjectM.ResistanceHelper.GetTooltip()
		ulong local177 = 0
		  = _AttributeDatas2.

		[instruction error - managed method being called is null]
		ulong local179 = 0

		_AttributeDatas11.Add(local179) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals112 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this12 = cS$<>8__locals112.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas12 = <>4__this12._AttributeDatas
		ProjectM.UI.InventorySubMenu menu12 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys23 = menu12.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys24 = menu12.AttributeKeys
		  = _AttributeDatas2.
		System.Int32 1 = 1

		System.String tooltip2 = ProjectM.ResistanceHelper.GetTooltip()
		ulong local190 = 0
		  = _AttributeDatas2.

		[instruction error - managed method being called is null]
		ulong local192 = 0

		_AttributeDatas12.Add(local192) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals113 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this13 = cS$<>8__locals113.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas13 = <>4__this13._AttributeDatas
		ProjectM.UI.InventorySubMenu menu13 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys25 = menu13.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys26 = menu13.AttributeKeys
		  = _AttributeDatas2.
		ulong local202 = 0

		System.String tooltip3 = ProjectM.ResistanceHelper.GetTooltip()
		ulong local204 = 0
		  = _AttributeDatas2.

		[instruction error - managed method being called is null]
		ulong local206 = 0

		_AttributeDatas13.Add(local206) //(T item)
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 cS$<>8__locals114 = this.CS$<>8__locals1
		ProjectM.UI.InventorySubMenuMapper <>4__this14 = cS$<>8__locals114.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> _AttributeDatas14 = <>4__this14._AttributeDatas
		ProjectM.UI.InventorySubMenu menu14 = this.menu
		ProjectM.UI.AttributeKeysSetting attributeKeys27 = menu14.AttributeKeys
		ProjectM.UI.AttributeKeysSetting attributeKeys28 = menu14.AttributeKeys
		  = _AttributeDatas2.
		System.Int32 2 = 2

		System.String tooltip4 = ProjectM.ResistanceHelper.GetTooltip()
		ulong local217 = 0
		  = _AttributeDatas2.

		[instruction error - managed method being called is null]



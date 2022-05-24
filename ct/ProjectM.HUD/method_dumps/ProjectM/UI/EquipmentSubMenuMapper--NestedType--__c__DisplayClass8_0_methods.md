Type: <>c__DisplayClass8_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper/<>c__DisplayClass8_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper/<>c__DisplayClass8_0
	System.Void <OnUpdate>b__1(Unity.Entities.Entity entity, ProjectM.Controller& controller, ProjectM.Network.LocalUser& localUser)
		ulong local4 = 0

		System.Boolean boolean = controller.TryGetSyncedEntity(local4) //(Entity& entity)

		if (boolean != False)
		    ProjectM.UI.EquipmentSubMenuMapper <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = <>4__this.Exists(local4) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this2 = this.<>4__this
		        ulong local13 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        ProjectM.Equipment componentData = <>4__this2.GetComponentData<ProjectM.Equipment>(local13) //(Entity entity)
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this4 = this.<>4__this
		        ProjectM.UI.EquipmentSubMenu menu = this.menu
		        UnityEngine.Sprite sprite_Head = menu.Sprite_Head

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager4 = <>4__this5.EntityManager
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this6 = this.<>4__this
		        ProjectM.UI.EquipmentSubMenu menu2 = this.menu
		        UnityEngine.Sprite sprite_Chest = menu2.Sprite_Chest

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this7 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this7.EntityManager
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this8 = this.<>4__this
		        ProjectM.UI.EquipmentSubMenu menu3 = this.menu
		        UnityEngine.Sprite sprite_Legs = menu3.Sprite_Legs

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this9 = this.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this9.EntityManager
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this10 = this.<>4__this
		        ProjectM.UI.EquipmentSubMenu menu4 = this.menu
		        UnityEngine.Sprite sprite_Feet = menu4.Sprite_Feet

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this11 = this.<>4__this

		        Unity.Entities.EntityManager entityManager7 = <>4__this11.EntityManager
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this12 = this.<>4__this
		        ProjectM.UI.EquipmentSubMenu menu5 = this.menu
		        UnityEngine.Sprite sprite_Gloves = menu5.Sprite_Gloves

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper/<>c__DisplayClass8_0
	System.Void <OnUpdate>b__2(Unity.Entities.Entity entity, ProjectM.Controller& controller, ProjectM.Network.LocalUser& localUser)

		System.Boolean boolean = controller.TryGetSyncedEntity()

		if (boolean != False)
		    ProjectM.UI.EquipmentSubMenuMapper <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>()
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this4 = this.<>4__this
		        ProjectM.UI.EquipmentSubMenu menu = this.menu
		        UnityEngine.Sprite sprite_Weapon = menu.Sprite_Weapon

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper/<>c__DisplayClass8_0
	System.Void <OnUpdate>b__3(Unity.Entities.Entity entity, ProjectM.Controller& controller, ProjectM.Network.LocalUser& localUser)

		System.Boolean boolean = controller.TryGetSyncedEntity()

		if (boolean != False)
		    ProjectM.UI.EquipmentSubMenuMapper <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>()
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this4 = this.<>4__this
		        ProjectM.UI.EquipmentSubMenu menu = this.menu
		        UnityEngine.Sprite sprite_Cloak = menu.Sprite_Cloak

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper/<>c__DisplayClass8_0
	System.Void <OnUpdate>b__4(Unity.Entities.Entity entity, ProjectM.Controller& controller, ProjectM.Network.LocalUser& localUser)

		System.Boolean boolean = controller.TryGetSyncedEntity()

		if (boolean != False)
		    ProjectM.UI.EquipmentSubMenuMapper <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>()
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		        ProjectM.UI.EquipmentSubMenuMapper <>4__this4 = this.<>4__this
		        ProjectM.UI.EquipmentSubMenu menu = this.menu
		        UnityEngine.Sprite sprite_Head = menu.Sprite_Head

		        ProjectM.UI.EquipmentSubMenuMapper.TryAddEquipmentItem()
		    endif
            
		    return
		    throw new System.NullReferenceException()



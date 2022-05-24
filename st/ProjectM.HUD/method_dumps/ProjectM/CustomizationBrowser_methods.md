Type: CustomizationBrowser


	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizationBrowser
	System.Void Awake()
		ulong local1 = 0
		this._ModelChanged = True
		this._PrevFaceKey = local1
		this._PrevFaceKey.CustomizationCategory = local1
		this._PrevHairKey.EquipmentPrefabGUID = local1
		this._PrevFeatureKey = local1
		this._PrevFeatureKey.CustomizationCategory = local1
		this._PrevAccessoryKey.EquipmentPrefabGUID = local1

		this.SetData()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizationBrowser
	System.Void SetData(System.Int32 genderIndex, System.Int32 skintoneColorIndex, System.Int32 faceIndex, System.Int32 eyeColorIndex, System.Int32 hairIndex, System.Int32 hairColorIndex, System.Int32 featuresIndex, System.Int32 accessoryIndex)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		instance.EndUpdate()
		System.Boolean local11 = genderIndex != this.GenderIndex
		this._ModelChanged = local11

		if (genderIndex == this.GenderIndex)

		    if (skintoneColorIndex == this.SkinColorIndex)

		        if (faceIndex == this.FaceIndex)

		            if (constant9 == this.EyeColorIndex)

		                if (constant8 == this.HairStyleIndex)

		                    if (constant7 == this.HairColorIndex)

		                        if (constant10 == this.FeatureIndex)

		                            if (constant3 != this.AccessoryIndex)
		                            endif
                                    
		                            this.HairColorIndex = 0
		                            this.GenderIndex = genderIndex
		                            this.SkinColorIndex = skintoneColorIndex
		                            this.FaceIndex = faceIndex
		                            this.EyeColorIndex = 0
		                            this.HairStyleIndex = 0
		                            this.FeatureIndex = 0
		                            this.AccessoryIndex = 0

		                            this.SetData()
		                        endif
                                
		                        return
		                        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizationBrowser
	System.Void SetData()
		ProjectM.HybridEquipmentUser _ModelInstance = this._ModelInstance
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ModelInstance, local4) //(Object x, Object y)

		if (boolean == False)

		    if (this._ModelChanged != boolean)
		    endif
            
		    ProjectM.HybridEquipmentUser _ModelInstance2 = this._ModelInstance
		    this._ModelChanged = True
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_ModelInstance2, local8) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.HybridEquipmentUser _ModelInstance3 = this._ModelInstance

		        UnityEngine.GameObject gameObject = _ModelInstance3.gameObject

		        UnityEngine.Object.Destroy(gameObject) //(Object obj)
		    endif
            
		    ProjectM.FeaturesCollection genderCollection = this.GenderCollection
		    ProjectM.Feature[] entries = genderCollection.Entries
		    System.Int32 genderIndex = this.GenderIndex
		    ProjectM.Feature feature = entries[genderIndex]
		    UnityEngine.GameObject prefab = feature.Prefab

		    UnityEngine.GameObject gameObject2 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(prefab) //(T original)

		    ProjectM.HybridEquipmentUser component = gameObject2.GetComponent<ProjectM.HybridEquipmentUser>()
		    this._ModelInstance = component

		    this.SetDefaultEquipment()
		endif
        
		ProjectM.HybridEquipmentUser _ModelInstance4 = this._ModelInstance

		UnityEngine.Transform transform = _ModelInstance4.transform
		UnityEngine.GameObject characterSpawnNode = this.CharacterSpawnNode

		UnityEngine.Transform transform2 = characterSpawnNode.transform

		transform.parent = transform2
		ProjectM.HybridEquipmentUser _ModelInstance5 = this._ModelInstance

		UnityEngine.Transform transform3 = _ModelInstance5.transform
		ulong local32 = 0

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		transform3.localPosition = local32
		ProjectM.HybridEquipmentUser _ModelInstance6 = this._ModelInstance

		UnityEngine.Transform transform4 = _ModelInstance6.transform

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z
		ulong local42 = 0

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		transform4.localRotation = local42
		ProjectM.HybridEquipmentUser _ModelInstance7 = this._ModelInstance

		UnityEngine.Animator componentInChildren = _ModelInstance7.GetComponentInChildren<UnityEngine.Animator>()
		ulong local51 = 0

		componentInChildren.Update(local51) //(Single deltaTime)
		ProjectM.HybridEquipmentUser _ModelInstance8 = this._ModelInstance
		ProjectM.FeaturesCollection faceCollection = _ModelInstance8.FaceCollection
		ProjectM.Feature[] entries2 = faceCollection.Entries
		System.Int32 faceIndex = this.FaceIndex
		ProjectM.Feature feature2 = entries2[faceIndex]
		UnityEngine.GameObject prefab2 = feature2.Prefab
		ulong local59 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(prefab2, local59) //(Object x, Object y)
		ulong local61 = 0

		if (boolean3 == False)
            goto INSN_18141FAF3
        endif

		ProjectM.AttachmentKey attachmentKey = ProjectM.AttachmentKey.CreateCustomizationKey()
		ProjectM.CustomizationCategoryEnum customizationCategory = attachmentKey.CustomizationCategory

		if (this._ModelChanged != local61)
            goto INSN_18141FA8B
        endif

		System.Boolean boolean4 = ProjectM.AttachmentKey.op_Inequality()

		if (boolean4 == False)
            goto INSN_18141FAF3
        endif

		INSN_18141FA8B:
		ProjectM.HybridEquipmentUser _ModelInstance9 = this._ModelInstance

		_ModelInstance9.RemoveAttachmentsOfType(2) //(CustomizationCategoryEnum customizationCategory)
		ProjectM.HybridEquipmentUser _ModelInstance10 = this._ModelInstance

		ProjectM.Hybrid.HybridEquipmentComponent component2 = prefab2.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		_ModelInstance10.AddAttachment()
		this._PrevFaceKey.CustomizationCategory = customizationCategory

		INSN_18141FAF3:
		ProjectM.HybridEquipmentUser _ModelInstance11 = this._ModelInstance
		ProjectM.FeaturesCollection hairCollection = _ModelInstance11.HairCollection
		ProjectM.Feature[] entries3 = hairCollection.Entries
		System.Int32 hairStyleIndex = this.HairStyleIndex
		ProjectM.Feature feature3 = entries3[hairStyleIndex]
		UnityEngine.GameObject prefab3 = feature3.Prefab
		ulong local80 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(prefab3, local80) //(Object x, Object y)

		if (boolean5 != False)
            goto INSN_18141FBAE
        endif

		if (this._ModelChanged != local61)
            goto INSN_18141FC63
        endif
		ProjectM.HybridEquipmentUser _ModelInstance12 = this._ModelInstance

		_ModelInstance12.RemoveAttachmentsOfType(4) //(CustomizationCategoryEnum customizationCategory)

		ProjectM.AttachmentKey attachmentKey2 = ProjectM.AttachmentKey.CreateCustomizationKey()
		ProjectM.CustomizationCategoryEnum customizationCategory2 = attachmentKey2.CustomizationCategory
		this._PrevHairKey.CustomizationCategory = customizationCategory2

		INSN_18141FBAE:

		ProjectM.AttachmentKey attachmentKey3 = ProjectM.AttachmentKey.CreateCustomizationKey()
		ProjectM.CustomizationCategoryEnum customizationCategory3 = attachmentKey3.CustomizationCategory

		if (this._ModelChanged != local61)
            goto INSN_18141FBFB
        endif

		System.Boolean boolean6 = ProjectM.AttachmentKey.op_Inequality()

		if (boolean6 == False)
            goto INSN_18141FC63
        endif

		INSN_18141FBFB:
		ProjectM.HybridEquipmentUser _ModelInstance13 = this._ModelInstance

		_ModelInstance13.RemoveAttachmentsOfType(4) //(CustomizationCategoryEnum customizationCategory)
		ProjectM.HybridEquipmentUser _ModelInstance14 = this._ModelInstance

		ProjectM.Hybrid.HybridEquipmentComponent component3 = prefab3.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		_ModelInstance14.AddAttachment()
		this._PrevHairKey.CustomizationCategory = customizationCategory3

		INSN_18141FC63:
		ProjectM.HybridEquipmentUser _ModelInstance15 = this._ModelInstance
		ProjectM.FeaturesCollection featureCollection = _ModelInstance15.FeatureCollection
		ProjectM.Feature[] entries4 = featureCollection.Entries
		System.Int32 featureIndex = this.FeatureIndex
		ProjectM.Feature feature4 = entries4[featureIndex]
		UnityEngine.GameObject prefab4 = feature4.Prefab
		ulong local106 = 0

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality(prefab4, local106) //(Object x, Object y)

		if (boolean7 != False)
            goto INSN_18141FD21
        endif

		if (this._ModelChanged != local61)
            goto INSN_18141FDDC
        endif
		ProjectM.HybridEquipmentUser _ModelInstance16 = this._ModelInstance

		_ModelInstance16.RemoveAttachmentsOfType(6) //(CustomizationCategoryEnum customizationCategory)

		ProjectM.AttachmentKey attachmentKey4 = ProjectM.AttachmentKey.CreateCustomizationKey()
		ProjectM.CustomizationCategoryEnum customizationCategory4 = attachmentKey4.CustomizationCategory
		this._PrevFeatureKey.CustomizationCategory = customizationCategory4

		INSN_18141FD21:

		ProjectM.AttachmentKey attachmentKey5 = ProjectM.AttachmentKey.CreateCustomizationKey()
		ProjectM.CustomizationCategoryEnum customizationCategory5 = attachmentKey5.CustomizationCategory

		if (this._ModelChanged != local61)
            goto INSN_18141FD71
        endif

		System.Boolean boolean8 = ProjectM.AttachmentKey.op_Inequality()

		if (boolean8 == False)
            goto INSN_18141FDDC
        endif

		INSN_18141FD71:
		ProjectM.HybridEquipmentUser _ModelInstance17 = this._ModelInstance

		_ModelInstance17.RemoveAttachmentsOfType(6) //(CustomizationCategoryEnum customizationCategory)
		ProjectM.HybridEquipmentUser _ModelInstance18 = this._ModelInstance

		ProjectM.Hybrid.HybridEquipmentComponent component4 = prefab4.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		_ModelInstance18.AddAttachment()
		this._PrevFeatureKey.CustomizationCategory = customizationCategory5

		INSN_18141FDDC:
		ProjectM.HybridEquipmentUser _ModelInstance19 = this._ModelInstance
		ProjectM.FeaturesCollection accessoryCollection = _ModelInstance19.AccessoryCollection
		ProjectM.Feature[] entries5 = accessoryCollection.Entries
		System.Int32 accessoryIndex = this.AccessoryIndex
		ProjectM.Feature feature5 = entries5[accessoryIndex]
		UnityEngine.GameObject prefab5 = feature5.Prefab
		ulong local132 = 0

		System.Boolean boolean9 = UnityEngine.Object.op_Inequality(prefab5, local132) //(Object x, Object y)

		if (boolean9 != False)
            goto INSN_18141FE9A
        endif

		if (this._ModelChanged != local61)
            goto INSN_18141FEF1
        endif
		ProjectM.HybridEquipmentUser _ModelInstance20 = this._ModelInstance

		_ModelInstance20.RemoveAttachmentsOfType(7) //(CustomizationCategoryEnum customizationCategory)

		ProjectM.AttachmentKey attachmentKey6 = ProjectM.AttachmentKey.CreateCustomizationKey()
		ProjectM.CustomizationCategoryEnum customizationCategory6 = attachmentKey6.CustomizationCategory
		this._PrevAccessoryKey.CustomizationCategory = customizationCategory6

		INSN_18141FE9A:

		ProjectM.AttachmentKey attachmentKey7 = ProjectM.AttachmentKey.CreateCustomizationKey()

		if (this._ModelChanged != local61)
            goto INSN_18141FF6D
        endif

		System.Boolean boolean10 = ProjectM.AttachmentKey.op_Inequality()

		if (boolean10 != False)
            goto INSN_18141FF6D
        endif

		INSN_18141FEF1:

		if (1 != 0)
            goto INSN_18141FFD8
        endif
		ProjectM.HybridEquipmentUser _ModelInstance21 = this._ModelInstance
		System.Int32 hairColorIndex = this.HairColorIndex

		_ModelInstance21.SetHairColor(hairColorIndex) //(Int32 index)
		ProjectM.HybridEquipmentUser _ModelInstance22 = this._ModelInstance
		System.Int32 skinColorIndex = this.SkinColorIndex

		_ModelInstance22.SetSkinColor(skinColorIndex) //(Int32 index)
		ProjectM.HybridEquipmentUser _ModelInstance23 = this._ModelInstance
		System.Int32 eyeColorIndex = this.EyeColorIndex

		_ModelInstance23.SetEyeColor(eyeColorIndex) //(Int32 index)
		return

		INSN_18141FF6D:

		_ModelInstance23.RemoveAttachmentsOfType(7) //(CustomizationCategoryEnum customizationCategory)

		ProjectM.Hybrid.HybridEquipmentComponent component5 = .GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		.AddAttachment()

		INSN_18141FFD8:

		System.Int32 int32 = UnityEngine.LayerMask.NameToLayer("Menu3D") //(String layerName)

		UnityEngine.Transform[] componentsInChildren = .GetComponentsInChildren<UnityEngine.Transform>()
		System.Int32 length = componentsInChildren.Length

		if (local61 >= length)
            goto INSN_18142005B
        endif
		UnityEngine.Transform transform5 = componentsInChildren[local61]

		UnityEngine.GameObject gameObject3 = transform5.gameObject

		gameObject3.layer = int32
		local61 += 1

		INSN_18142005B:

		UnityEngine.Transform transform6 = .transform

		UnityEngine.Renderer[] componentsInChildren2 = transform6.GetComponentsInChildren<UnityEngine.Renderer>()
		System.Int32 length2 = componentsInChildren2.Length

		if (local61 >= length2)
            goto INSN_1814200C3
        endif
		UnityEngine.Renderer renderer = componentsInChildren2[local61]

		renderer.renderingLayerMask = 128
		local61 += 1

		INSN_1814200C3:

		UnityEngine.Transform transform7 = .transform

		UnityEngine.Light[] componentsInChildren3 = transform7.GetComponentsInChildren<UnityEngine.Light>()
		System.Int32 length3 = componentsInChildren3.Length

		if (local61 >= length3)
            goto INSN_18141FEFA
        endif
		UnityEngine.Light light = componentsInChildren3[local61]

		light.renderingLayerMask = 128
		local61 += 1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizationBrowser
	System.Void SetDefaultEquipment()
		ProjectM.DefaultEquipmentCollection equipmentCollection = this.EquipmentCollection
		UnityEngine.GameObject boots = equipmentCollection.Boots

		ProjectM.EquippableComponent component = boots.GetComponent<ProjectM.EquippableComponent>()
		ProjectM.DefaultEquipmentCollection equipmentCollection2 = this.EquipmentCollection
		UnityEngine.GameObject boots2 = equipmentCollection2.Boots

		ProjectM.PrefabGuidComponent component2 = boots2.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component2.GuidHash

		ProjectM.AttachmentKey attachmentKey = ProjectM.AttachmentKey.CreateEquipmentKey()
		ProjectM.DefaultEquipmentCollection equipmentCollection3 = this.EquipmentCollection
		UnityEngine.GameObject chest = equipmentCollection3.Chest

		ProjectM.EquippableComponent component3 = chest.GetComponent<ProjectM.EquippableComponent>()
		ProjectM.DefaultEquipmentCollection equipmentCollection4 = this.EquipmentCollection
		UnityEngine.GameObject chest2 = equipmentCollection4.Chest

		ProjectM.PrefabGuidComponent component4 = chest2.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash2 = component4.GuidHash

		ProjectM.AttachmentKey attachmentKey2 = ProjectM.AttachmentKey.CreateEquipmentKey()
		ProjectM.DefaultEquipmentCollection equipmentCollection5 = this.EquipmentCollection
		UnityEngine.GameObject gloves = equipmentCollection5.Gloves

		ProjectM.EquippableComponent component5 = gloves.GetComponent<ProjectM.EquippableComponent>()
		ProjectM.DefaultEquipmentCollection equipmentCollection6 = this.EquipmentCollection
		UnityEngine.GameObject gloves2 = equipmentCollection6.Gloves

		ProjectM.PrefabGuidComponent component6 = gloves2.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash3 = component6.GuidHash

		ProjectM.AttachmentKey attachmentKey3 = ProjectM.AttachmentKey.CreateEquipmentKey()
		ProjectM.DefaultEquipmentCollection equipmentCollection7 = this.EquipmentCollection
		UnityEngine.GameObject legs = equipmentCollection7.Legs

		ProjectM.EquippableComponent component7 = legs.GetComponent<ProjectM.EquippableComponent>()
		ProjectM.DefaultEquipmentCollection equipmentCollection8 = this.EquipmentCollection
		UnityEngine.GameObject legs2 = equipmentCollection8.Legs

		ProjectM.PrefabGuidComponent component8 = legs2.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash4 = component8.GuidHash

		ProjectM.AttachmentKey attachmentKey4 = ProjectM.AttachmentKey.CreateEquipmentKey()
		ProjectM.HybridEquipmentUser _ModelInstance = this._ModelInstance

		if (_ModelInstance.FemaleVampire == False)
		    ProjectM.Hybrid.HybridEquipmentComponent model = component.Model

		    ProjectM.Hybrid.HybridEquipmentComponent component9 = model.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()
		    ulong local48 = 0

		    _ModelInstance.AddAttachment()
		    ProjectM.Hybrid.HybridEquipmentComponent model2 = component3.Model
		    ProjectM.HybridEquipmentUser _ModelInstance2 = this._ModelInstance

		    ProjectM.Hybrid.HybridEquipmentComponent component10 = model2.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		    _ModelInstance2.AddAttachment()
		    ProjectM.Hybrid.HybridEquipmentComponent model3 = component5.Model
		    ProjectM.HybridEquipmentUser _ModelInstance3 = this._ModelInstance

		    ProjectM.Hybrid.HybridEquipmentComponent component11 = model3.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		    _ModelInstance3.AddAttachment()
		else
		    ProjectM.Hybrid.HybridEquipmentComponent femaleModel = component.FemaleModel

		    ProjectM.Hybrid.HybridEquipmentComponent component12 = femaleModel.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()
		    ulong local58 = 0

		    _ModelInstance.AddAttachment()
		    ProjectM.Hybrid.HybridEquipmentComponent femaleModel2 = component3.FemaleModel
		    ProjectM.HybridEquipmentUser _ModelInstance4 = this._ModelInstance

		    ProjectM.Hybrid.HybridEquipmentComponent component13 = femaleModel2.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		    _ModelInstance4.AddAttachment()
		    ProjectM.Hybrid.HybridEquipmentComponent femaleModel3 = component5.FemaleModel
		    ProjectM.HybridEquipmentUser _ModelInstance5 = this._ModelInstance

		    ProjectM.Hybrid.HybridEquipmentComponent component14 = femaleModel3.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		    _ModelInstance5.AddAttachment()
		    ProjectM.Hybrid.HybridEquipmentComponent femaleModel4 = component7.FemaleModel
		endif
        
		ProjectM.HybridEquipmentUser _ModelInstance6 = this._ModelInstance

		ProjectM.Hybrid.HybridEquipmentComponent component15 = femaleModel4.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		_ModelInstance6.AddAttachment()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizationBrowser
	System.Void .ctor()

		base..ctor()
		return



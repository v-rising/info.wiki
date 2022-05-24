Type: HybridEquipmentUser


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void Awake()
		ulong local1 = 0
		ProjectM.Hybrid.CustomizationColors customizationColors = new ProjectM.Hybrid.CustomizationColors()

		customizationColors..ctor()
		this._CustomizationColors = customizationColors
		System.Collections.Generic.List`1<UnityEngine.Transform> _TransformComponents = ProjectM.HybridEquipmentUser._TransformComponents

		_TransformComponents.Clear()
		UnityEngine.Transform rootBone = this.RootBone
		System.Collections.Generic.List`1<UnityEngine.Transform> _TransformComponents2 = ProjectM.HybridEquipmentUser._TransformComponents

		rootBone.GetComponentsInChildren<UnityEngine.Transform>(_TransformComponents2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.Transform> _TransformComponents3 = ProjectM.HybridEquipmentUser._TransformComponents
		System.Int32 _size = _TransformComponents3._size
		ProjectM.HybridEquipmentUser/BoneMapping[] local9 = new ProjectM.HybridEquipmentUser/BoneMapping[_size]
		this._BonesMappings = local9
		ulong local10 = 0
		System.Collections.Generic.List`1<UnityEngine.Transform> _TransformComponents4 = ProjectM.HybridEquipmentUser._TransformComponents

		if (local10 < )
		    System.Collections.Generic.List`1<UnityEngine.Transform> _TransformComponents5 = ProjectM.HybridEquipmentUser._TransformComponents
		    ProjectM.HybridEquipmentUser/BoneMapping[] _BonesMappings = this._BonesMappings

		    System.String name = .name
		    local10 += 2
		    local10 += _BonesMappings
		    local10.m_value = name
		    local10 += 1
		endif
        

		ProjectM.Hybrid.HybridModelRendererComponent component = base.GetComponent<ProjectM.Hybrid.HybridModelRendererComponent>()
		this._HybridModelRendererComponent = component

		ProjectM.Hybrid.HybridModelBonesComponent component2 = base.GetComponent<ProjectM.Hybrid.HybridModelBonesComponent>()
		this._HybridModelBonesComponent = component2

		ProjectM.Hybrid.HybridModelAnimationComponent component3 = base.GetComponent<ProjectM.Hybrid.HybridModelAnimationComponent>()
		this._HybridModelAnimationComponent = component3
		ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances> structList = new ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances>()
		System.Int64 local22 = 10

		structList..ctor(local22) //(Int32 capacity)
		this._CurrentAttached = structList
		UnityEngine.SkinnedMeshRenderer cloakBottom = this.CloakBottom
		ulong local25 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(cloakBottom, local25) //(Object x, Object y)

		if (boolean == False)
            goto INSN_18487D42D
        endif
		MagicaCloth.ColliderComponent[] cloakColliders = this.CloakColliders
		System.Int32 length = cloakColliders.Length

		if (local10 >= length)
            goto INSN_18487D40B
        endif
		MagicaCloth.ColliderComponent colliderComponent = cloakColliders[local10]

		UnityEngine.GameObject gameObject = colliderComponent.gameObject
		ulong local33 = 0

		gameObject.SetActive(local33) //(Boolean value)
		local10 += 1

		INSN_18487D40B:
		UnityEngine.SkinnedMeshRenderer cloakBottom2 = this.CloakBottom

		UnityEngine.GameObject gameObject2 = cloakBottom2.gameObject
		ulong local38 = 0

		gameObject2.SetActive(local38) //(Boolean value)

		INSN_18487D42D:
		ProjectM.Hybrid.HybridModelRendererComponent _HybridModelRendererComponent = this._HybridModelRendererComponent
		ProjectM.Hybrid.CustomizationColors _CustomizationColors = this._CustomizationColors
		_HybridModelRendererComponent.CustomizationColors = _CustomizationColors
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void RefreshCustomizationColors()
		ProjectM.ColorCollection hairColorCollection = this.HairColorCollection
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(hairColorCollection, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.ColorCollection hairColorCollection2 = this.HairColorCollection
		    UnityEngine.Color[] colors = hairColorCollection2.Colors
		    ProjectM.Hybrid.CustomizationColors _CustomizationColors = this._CustomizationColors
		    System.Int32 hairColorIndex = _CustomizationColors.HairColorIndex
		    System.Int32 length = colors.Length

		    if (length > hairColorIndex)
		        hairColorCollection2 += hairColorCollection2
		        _CustomizationColors.HairColor = 
		    endif
            
		    ProjectM.ColorCollection skinColorCollection = this.SkinColorCollection
		    ulong local12 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(skinColorCollection, local12) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18487D6D3
            endif
		    ProjectM.ColorCollection skinColorCollection2 = this.SkinColorCollection
		    UnityEngine.Color[] colors2 = skinColorCollection2.Colors
		    ProjectM.Hybrid.CustomizationColors _CustomizationColors2 = this._CustomizationColors
		    System.Int32 skinColorIndex = _CustomizationColors2.SkinColorIndex
		    System.Int32 length2 = colors2.Length

		    if (length2 <= skinColorIndex)
                goto INSN_18487D6D3
            endif
		    skinColorCollection2 += skinColorCollection2
		    _CustomizationColors2.SkinColor = 

		    INSN_18487D6D3:
		    ProjectM.ColorCollection eyeColorCollection = this.EyeColorCollection
		    ulong local21 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(eyeColorCollection, local21) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18487D754
            endif
		    ProjectM.ColorCollection eyeColorCollection2 = this.EyeColorCollection
		    UnityEngine.Color[] colors3 = eyeColorCollection2.Colors
		    ProjectM.Hybrid.CustomizationColors _CustomizationColors3 = this._CustomizationColors
		    System.Int32 eyeColorIndex = _CustomizationColors3.EyeColorIndex
		    System.Int32 length3 = colors3.Length

		    if (length3 <= eyeColorIndex)
                goto INSN_18487D754
            endif
		    eyeColorCollection2 += eyeColorCollection2
		    _CustomizationColors3.EyeColor = 

		    INSN_18487D754:
		    ProjectM.Hybrid.HybridModelRendererComponent _HybridModelRendererComponent = this._HybridModelRendererComponent

		    _HybridModelRendererComponent.UpdateCustomizationColors()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void SetHairColor(System.Int32 index)
		ProjectM.ColorCollection hairColorCollection = this.HairColorCollection
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(hairColorCollection, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.ColorCollection hairColorCollection2 = this.HairColorCollection
		    ProjectM.Hybrid.CustomizationColors _CustomizationColors = this._CustomizationColors
		    UnityEngine.Color[] colors = hairColorCollection2.Colors
		    boolean += boolean
		    _CustomizationColors.HairColor = 
		endif
        
		ProjectM.Hybrid.CustomizationColors _CustomizationColors2 = this._CustomizationColors
		_CustomizationColors2.HairColorIndex = index
		ProjectM.Hybrid.HybridModelRendererComponent _HybridModelRendererComponent = this._HybridModelRendererComponent

		_HybridModelRendererComponent.UpdateCustomizationColors()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void SetSkinColor(System.Int32 index)
		ProjectM.ColorCollection skinColorCollection = this.SkinColorCollection
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(skinColorCollection, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.ColorCollection skinColorCollection2 = this.SkinColorCollection
		    ProjectM.Hybrid.CustomizationColors _CustomizationColors = this._CustomizationColors
		    UnityEngine.Color[] colors = skinColorCollection2.Colors
		    boolean += boolean
		    _CustomizationColors.SkinColor = 
		endif
        
		ProjectM.Hybrid.CustomizationColors _CustomizationColors2 = this._CustomizationColors
		_CustomizationColors2.SkinColorIndex = index
		ProjectM.Hybrid.HybridModelRendererComponent _HybridModelRendererComponent = this._HybridModelRendererComponent

		_HybridModelRendererComponent.UpdateCustomizationColors()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void SetEyeColor(System.Int32 index)
		ProjectM.ColorCollection eyeColorCollection = this.EyeColorCollection
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(eyeColorCollection, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.ColorCollection eyeColorCollection2 = this.EyeColorCollection
		    ProjectM.Hybrid.CustomizationColors _CustomizationColors = this._CustomizationColors
		    UnityEngine.Color[] colors = eyeColorCollection2.Colors
		    boolean += boolean
		    _CustomizationColors.EyeColor = 
		endif
        
		ProjectM.Hybrid.CustomizationColors _CustomizationColors2 = this._CustomizationColors
		_CustomizationColors2.EyeColorIndex = index
		ProjectM.Hybrid.HybridModelRendererComponent _HybridModelRendererComponent = this._HybridModelRendererComponent

		_HybridModelRendererComponent.UpdateCustomizationColors()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void AddAttachment(ProjectM.AttachmentKey attachmentKey, ProjectM.Hybrid.HybridEquipmentComponent prefab, System.Boolean isLocalPlayer)
		ulong local9 = 0

		UnityEngine.Transform transform = base.transform

		ProjectM.Hybrid.HybridEquipmentComponent hybridEquipmentComponent = UnityEngine.Object.Instantiate<ProjectM.Hybrid.HybridEquipmentComponent>(prefab, transform) //(T original, Transform parent)

		UnityEngine.GameObject gameObject = hybridEquipmentComponent.gameObject
		System.Byte _ClothQualityFlag = UnityEngine.Rendering.HighDefinition.VisionManager._ClothQualityFlag

		ProjectM.Hybrid.HybridModelSystem.ProcessInstanceClothSettings(gameObject, _ClothQualityFlag, isLocalPlayer) //(GameObject instance, Byte globalClothQualityFlag, Boolean isLocalCharacter)

		ProjectM.Hybrid.HybridEquipmentComponent component = gameObject.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		System.Boolean boolean = gameObject.TryGetComponent<ProjectM.Hybrid.HybridModelRendererComponent>()

		if (boolean != False)
		    ProjectM.Hybrid.HybridModelRendererComponent _HybridModelRendererComponent = this._HybridModelRendererComponent

		    _HybridModelRendererComponent.AddHybridRenderer()
		    ProjectM.Hybrid.CustomizationColors _CustomizationColors = this._CustomizationColors
		    local5.m_value = _CustomizationColors

		    local5.UpdateCustomizationColors()
		endif
        

		System.Boolean boolean2 = gameObject.TryGetComponent<ProjectM.Hybrid.HybridModelAnimationListenerComponent>()

		if (boolean2 == False)
            goto INSN_18487BB7C
        endif
		ProjectM.Hybrid.HybridModelAnimationComponent _HybridModelAnimationComponent = this._HybridModelAnimationComponent
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelAnimationListenerComponent> animationListeners = _HybridModelAnimationComponent.AnimationListeners

		animationListeners.Add()

		INSN_18487BB7C:

		System.Boolean boolean3 = gameObject.TryGetComponent<ProjectM.Hybrid.HybridEquipmentCloakComponent>()

		if (boolean3 == False)
            goto INSN_18487BCF1
        endif
		UnityEngine.SkinnedMeshRenderer cloakBottom = this.CloakBottom
		ulong local29 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(cloakBottom, local29) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_18487BCF1
        endif
		  = local7.
		ulong local32 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(cloakBottom, local32) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_18487BCF1
        endif
		UnityEngine.SkinnedMeshRenderer cloakBottom2 = this.CloakBottom
		  = local7.

		cloakBottom2.SetMaterial(local32) //(Material m)
		UnityEngine.SkinnedMeshRenderer cloakBottom3 = this.CloakBottom

		UnityEngine.GameObject gameObject2 = cloakBottom3.gameObject
		System.Int64 local40 = 1

		gameObject2.SetActive(local40) //(Boolean value)
		MagicaCloth.ColliderComponent[] cloakColliders = this.CloakColliders
		ulong local42 = 0
		ulong local43 = 0
		System.Int32 length = cloakColliders.Length

		if (local43 >= length)
            goto INSN_18487BCC3
        endif
		MagicaCloth.ColliderComponent colliderComponent = cloakColliders[local42]

		UnityEngine.GameObject gameObject3 = colliderComponent.gameObject
		ulong local48 = 0
		System.Int64 local49 = 1

		gameObject3.SetActive(local49) //(Boolean value)
		local42 += 1

		INSN_18487BCC3:
		ProjectM.Hybrid.HybridModelRendererComponent _HybridModelRendererComponent2 = this._HybridModelRendererComponent
		  = local7.
		UnityEngine.SkinnedMeshRenderer cloakBottom4 = this.CloakBottom

		_HybridModelRendererComponent2.SetOriginalMaterialForRendererNotNested(cloakBottom4, local48) //(Renderer renderer, Material material)

		INSN_18487BCF1:

		System.Boolean boolean6 = gameObject.TryGetComponent<ProjectM.Hybrid.PetView>()

		if (boolean6 == False)
            goto INSN_18487BD37
        endif

		ProjectM.Hybrid.DummyPetDriver componentInChildren = base.GetComponentInChildren<ProjectM.Hybrid.DummyPetDriver>()

		componentInChildren.AddPet()

		INSN_18487BD37:

		ProjectM.HybridEquipmentSkinnedMesh[] componentsInChildren = gameObject.GetComponentsInChildren<ProjectM.HybridEquipmentSkinnedMesh>()
		ulong local57 = 0
		ulong local58 = 0
		System.Int32 length2 = componentsInChildren.Length

		if (local58 >= length2)
            goto INSN_18487C2DD
        endif
		ProjectM.HybridEquipmentSkinnedMesh hybridEquipmentSkinnedMesh = componentsInChildren[local57]

		UnityEngine.SkinnedMeshRenderer component2 = hybridEquipmentSkinnedMesh.GetComponent<UnityEngine.SkinnedMeshRenderer>()
		System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> dictionary = new System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform>()

		dictionary..ctor()

		UnityEngine.Transform[] bones = component2.bones
		ulong local65 = 0

		if (local65 < bones.Length)
		    ProjectM.HybridEquipmentUser/BoneMapping[] _BonesMappings = this._BonesMappings
		    UnityEngine.Transform transform2 = bones[local65]

		    System.String name = transform2.name

		    System.Boolean boolean7 = ProjectM.HybridEquipmentUser.TryFindBone(_BonesMappings, name, local9) //(BoneMapping[] skeletonBones, String boneName, Int32& index)

		    if (boolean7 != False)
		        MagicaCloth.MagicaMeshCloth magicaMeshCloth = hybridEquipmentSkinnedMesh.magicaMeshCloth
		        ulong local74 = 0

		        System.Boolean boolean8 = UnityEngine.Object.op_Inequality(magicaMeshCloth, local74) //(Object x, Object y)

		        if (boolean8 != False)
		            ProjectM.HybridEquipmentUser/BoneMapping[] _BonesMappings2 = this._BonesMappings
		            local9 += local9
		            UnityEngine.Transform transform3 = bones[local65]
		            throw new System.NullReferenceException()
		        else
		        endif
                
		        ProjectM.HybridEquipmentUser/BoneMapping[] _BonesMappings3 = this._BonesMappings
		        local9 += local9
		        throw new System.IndexOutOfRangeException()
		    endif
            
		    local65 += 1
		endwhile
        
		goto INSN_18487CDBC
        

		component2.bones = bones
		MagicaCloth.MagicaMeshCloth magicaMeshCloth2 = hybridEquipmentSkinnedMesh.magicaMeshCloth
		ulong local84 = 0

		System.Boolean boolean9 = UnityEngine.Object.op_Inequality(magicaMeshCloth2, local84) //(Object x, Object y)

		if (boolean9 == False)
            goto INSN_18487C2C3
        endif
		MagicaCloth.MagicaMeshCloth magicaMeshCloth3 = hybridEquipmentSkinnedMesh.magicaMeshCloth

		MagicaCloth.VirtualMeshDeformer deformer = magicaMeshCloth3.Deformer

		deformer.ReplaceBone(dictionary) //(Dictionary`2 boneReplaceDict)
		System.Boolean useHead = hybridEquipmentSkinnedMesh.useHead
		System.Int64 local91 = 1
		MagicaCloth.ColliderComponent[][] local92 = new MagicaCloth.ColliderComponent[][1]
		local92[0] = local93

		ProjectM.HybridEquipmentUser.<AddAttachment>g__SetColliders|36_0()
		System.Boolean useTorso = hybridEquipmentSkinnedMesh.useTorso
		System.Int64 local96 = 1
		MagicaCloth.ColliderComponent[][] local97 = new MagicaCloth.ColliderComponent[][1]
		local97[0] = local98

		ProjectM.HybridEquipmentUser.<AddAttachment>g__SetColliders|36_0()
		System.Boolean useArms = hybridEquipmentSkinnedMesh.useArms
		System.Int64 local101 = 2
		MagicaCloth.ColliderComponent[][] local102 = new MagicaCloth.ColliderComponent[][2]
		local102[0] = local103
		local102[1] = local104

		ProjectM.HybridEquipmentUser.<AddAttachment>g__SetColliders|36_0()
		System.Boolean useLegs = hybridEquipmentSkinnedMesh.useLegs
		System.Int64 local107 = 2
		MagicaCloth.ColliderComponent[][] local108 = new MagicaCloth.ColliderComponent[][2]
		local108[0] = local109
		local108[1] = local110

		ProjectM.HybridEquipmentUser.<AddAttachment>g__SetColliders|36_0()
		System.Boolean useCloak = hybridEquipmentSkinnedMesh.useCloak
		System.Int64 local113 = 1
		MagicaCloth.ColliderComponent[][] local114 = new MagicaCloth.ColliderComponent[][1]
		local114[0] = local115

		ProjectM.HybridEquipmentUser.<AddAttachment>g__SetColliders|36_0()
		System.Boolean useMount = hybridEquipmentSkinnedMesh.useMount
		System.Int64 local118 = 1
		MagicaCloth.ColliderComponent[][] local119 = new MagicaCloth.ColliderComponent[][1]
		local119[0] = local120

		ProjectM.HybridEquipmentUser.<AddAttachment>g__SetColliders|36_0()

		INSN_18487C2C3:
		local57 += 1

		INSN_18487C2DD:
		ProjectM.HybridEquipmentAttachment[] attachments = component.Attachments
		ulong local123 = 0

		if (local123 >= attachments.Length)
            goto INSN_18487CB60
        endif
		ProjectM.HybridEquipmentAttachment hybridEquipmentAttachment = attachments[local123]
		ulong local125 = 0
		ProjectM.Hybrid.HybridModelBonesComponent _HybridModelBonesComponent = this._HybridModelBonesComponent
		ProjectM.Hybrid.HybridModelBonesComponent/HybridBone[] bones2 = _HybridModelBonesComponent.Bones
		ulong local128 = 0

		if (local128 >= bones2.Length)
            goto INSN_18487C388
        endif
		local128 += 2
		local128 += local128
		Stunlock.Sequencer.HybridBoneEnum targetBone = hybridEquipmentAttachment.TargetBone

		if ( != targetBone)
		    local128 += 1
		endwhile
        
		goto INSN_18487CEAF
        

		INSN_18487C388:
		ulong local131 = 0

		System.Boolean boolean10 = UnityEngine.Object.op_Inequality(local125, local131) //(Object x, Object y)

		if (boolean10 != False)
            goto INSN_18487C473
        endif
		Stunlock.Sequencer.HybridBoneEnum targetBone2 = hybridEquipmentAttachment.TargetBone

		System.String name2 = gameObject.name

		UnityEngine.GameObject gameObject4 = base.gameObject

		System.String name3 = gameObject4.name

		System.String string = System.String.Format("Can't find bone {0} for equipment: {1} on _HybridModelBonesComponent on: {2}", targetBone2, name2, name3) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.GameObject gameObject5 = base.gameObject

		UnityEngine.Debug.LogError(string, gameObject5) //(Object message, Object context)
		local123 += 1

		INSN_18487C473:

		UnityEngine.Transform transform4 = string.transform

		transform4.SetParent()

		UnityEngine.Transform transform5 = string.transform
		  = string.

		transform5.set_localPosition()

		UnityEngine.Transform transform6 = string.transform
		  = string.

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		transform6.set_localRotation()

		if (quaternion == 0)
            goto INSN_18487CB54
        endif
		ulong local157 = 0
		  = quaternion.
		  = string.

		if (local157 >= quaternion)
            goto INSN_18487CB4B
        endif
		System.Int32 1 = 1
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents = ProjectM.HybridEquipmentUser._ColliderComponents

		_ColliderComponents.Clear()

		if (constant218 == 0)
            goto INSN_18487C658
        endif
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents2 = ProjectM.HybridEquipmentUser._ColliderComponents
		MagicaCloth.ColliderComponent[] headColliders = this.HeadColliders

		_ColliderComponents2.AddRange(headColliders) //(IEnumerable`1 collection)

		INSN_18487C658:

		if (constant218 == 0)
            goto INSN_18487C6AE
        endif
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents3 = ProjectM.HybridEquipmentUser._ColliderComponents
		MagicaCloth.ColliderComponent[] neckColliders = this.NeckColliders

		_ColliderComponents3.AddRange(neckColliders) //(IEnumerable`1 collection)

		INSN_18487C6AE:

		if (constant218 == 0)
            goto INSN_18487C704
        endif
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents4 = ProjectM.HybridEquipmentUser._ColliderComponents
		MagicaCloth.ColliderComponent[] chestColliders = this.ChestColliders

		_ColliderComponents4.AddRange(chestColliders) //(IEnumerable`1 collection)

		INSN_18487C704:

		if (constant218 == 0)
            goto INSN_18487C75D
        endif
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents5 = ProjectM.HybridEquipmentUser._ColliderComponents
		MagicaCloth.ColliderComponent[] gutColliders = this.GutColliders

		_ColliderComponents5.AddRange(gutColliders) //(IEnumerable`1 collection)

		INSN_18487C75D:

		if (constant218 == 0)
            goto INSN_18487C7B6
        endif
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents6 = ProjectM.HybridEquipmentUser._ColliderComponents
		MagicaCloth.ColliderComponent[] pelvisColliders = this.PelvisColliders

		_ColliderComponents6.AddRange(pelvisColliders) //(IEnumerable`1 collection)

		INSN_18487C7B6:

		if (constant218 == 0)
            goto INSN_18487C80F
        endif
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents7 = ProjectM.HybridEquipmentUser._ColliderComponents
		MagicaCloth.ColliderComponent[] leftLegColliders = this.LeftLegColliders

		_ColliderComponents7.AddRange(leftLegColliders) //(IEnumerable`1 collection)

		INSN_18487C80F:

		if (constant218 == 0)
            goto INSN_18487C868
        endif
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents8 = ProjectM.HybridEquipmentUser._ColliderComponents
		MagicaCloth.ColliderComponent[] rightLegColliders = this.RightLegColliders

		_ColliderComponents8.AddRange(rightLegColliders) //(IEnumerable`1 collection)

		INSN_18487C868:

		if (constant218 == 0)
            goto INSN_18487C8BE
        endif
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents9 = ProjectM.HybridEquipmentUser._ColliderComponents
		MagicaCloth.ColliderComponent[] leftArmColliders = this.LeftArmColliders

		_ColliderComponents9.AddRange(leftArmColliders) //(IEnumerable`1 collection)

		INSN_18487C8BE:

		if ( == 0)
            goto INSN_18487C916
        endif
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents10 = ProjectM.HybridEquipmentUser._ColliderComponents
		MagicaCloth.ColliderComponent[] rightArmColliders = this.RightArmColliders

		_ColliderComponents10.AddRange(rightArmColliders) //(IEnumerable`1 collection)

		INSN_18487C916:

		if ( == 0)
            goto INSN_18487C96E
        endif
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents11 = ProjectM.HybridEquipmentUser._ColliderComponents
		MagicaCloth.ColliderComponent[] cloakColliders2 = this.CloakColliders

		_ColliderComponents11.AddRange(cloakColliders2) //(IEnumerable`1 collection)

		INSN_18487C96E:
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> _ColliderComponents12 = ProjectM.HybridEquipmentUser._ColliderComponents

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean11 = .MoveNext()

		if (boolean11 == False)
            goto INSN_18487CAA3
        endif

		System.Boolean boolean12 = UnityEngine.Object.op_Implicit()

		if (boolean12 == False)
            goto INSN_18487CA57
        endif

		local158.AddCollider(local9) //(ColliderComponent collider)

		INSN_18487CA57:

		System.Boolean boolean13 = UnityEngine.Object.op_Implicit()

		if (boolean13 == False)
            goto INSN_18487C9F0
        endif

		.AddCollider(local9) //(ColliderComponent collider)

		INSN_18487CAA3:
		local9 += 1

		.Dispose()

		if (local9 != 0)
            goto INSN_18487CE6E
        endif

		if (local9 == 0)
            goto INSN_18487CB43
        endif
		System.Int32 -1 = 4294967295

		INSN_18487CB43:
		local157 += 1

		INSN_18487CB4B:

		INSN_18487CB54:
		local123 += 1

		INSN_18487CB60:

		ProjectM.Hybrid.HybridEquipmentComponent component3 = gameObject.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void RemoveAttachment(ProjectM.AttachmentKey attachmentKey)
		ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances> _CurrentAttached = this._CurrentAttached
		ulong local3 = 0

		while (local3 < )
		    T[] values = _CurrentAttached.Values
		    ProjectM.CustomizationCategoryEnum customizationCategory = attachmentKey.CustomizationCategory
		    System.Int32 0 = 0

		    [instruction error - managed method being called is null]
		    ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances> _CurrentAttached2 = this._CurrentAttached

		    if (0 == 0)
		        local3 += 1
		    endwhile
            
		    goto INSN_18487DE6F
            
		    T[] values2 = _CurrentAttached2.Values
		    System.Int32 0 = 0

		    System.Boolean boolean = _CurrentAttached2.TryGetComponent<ProjectM.Hybrid.HybridModelRendererComponent>(local3) //(T& component)

		    if (boolean == False)
                goto INSN_18487DC83
            endif
		    ProjectM.Hybrid.HybridModelRendererComponent _HybridModelRendererComponent = this._HybridModelRendererComponent

		    _HybridModelRendererComponent.RemoveHybridRenderer(local3) //(HybridModelRendererComponent hybridRenderer)

		    INSN_18487DC83:

		    System.Boolean boolean2 = _HybridModelRendererComponent.TryGetComponent<ProjectM.Hybrid.HybridModelAnimationListenerComponent>(local3) //(T& component)

		    if (boolean2 == False)
                goto INSN_18487DCCF
            endif
		    ProjectM.Hybrid.HybridModelAnimationComponent _HybridModelAnimationComponent = this._HybridModelAnimationComponent
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelAnimationListenerComponent> animationListeners = _HybridModelAnimationComponent.AnimationListeners

		    System.Boolean boolean3 = animationListeners.Remove(local3) //(T item)

		    INSN_18487DCCF:

		    System.Boolean boolean4 = animationListeners.TryGetComponent<ProjectM.Hybrid.HybridEquipmentCloakComponent>(local3) //(T& component)

		    if (boolean4 == False)
                goto INSN_18487DDB9
            endif
		    UnityEngine.SkinnedMeshRenderer cloakBottom = this.CloakBottom
		    ulong local20 = 0

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality(cloakBottom, local20) //(Object x, Object y)

		    if (boolean5 == False)
                goto INSN_18487DDB9
            endif
		    UnityEngine.SkinnedMeshRenderer cloakBottom2 = this.CloakBottom
		    ulong local24 = 0

		    cloakBottom2.SetMaterial(local24) //(Material m)
		    UnityEngine.SkinnedMeshRenderer cloakBottom3 = this.CloakBottom

		    UnityEngine.GameObject gameObject = cloakBottom3.gameObject
		    ulong local29 = 0

		    gameObject.SetActive(local29) //(Boolean value)
		    MagicaCloth.ColliderComponent[] cloakColliders = this.CloakColliders
		    System.Int32 length = cloakColliders.Length

		    if (local3 >= length)
                goto INSN_18487DDB9
            endif
		    MagicaCloth.ColliderComponent colliderComponent = cloakColliders[local3]

		    UnityEngine.GameObject gameObject2 = colliderComponent.gameObject
		    ulong local36 = 0

		    gameObject2.SetActive(local36) //(Boolean value)
		    local3 += 1

		    INSN_18487DDB9:
		      = local3.

		    if (local3 >= gameObject2)
                goto INSN_18487DE20
            endif

		    UnityEngine.GameObject gameObject3 = local3.gameObject

		    UnityEngine.Object.Destroy(gameObject3) //(Object obj)
		    local3 += 1

		    INSN_18487DE20:

		    UnityEngine.GameObject gameObject4 = local3.gameObject

		    UnityEngine.Object.Destroy(gameObject4) //(Object obj)
		    ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances> _CurrentAttached3 = this._CurrentAttached

		    _CurrentAttached3.RemoveAtSwapBack(local3) //(Int32 index)

		    INSN_18487DE6F:
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Boolean HasAttachmentOfType(ProjectM.CustomizationCategoryEnum customizationCategory, System.Int32 index)
		ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances> _CurrentAttached = this._CurrentAttached
		ulong local4 = 0
		System.Int32 _Count = _CurrentAttached._Count

		while (local4 < _Count)
		    T[] values = _CurrentAttached.Values
		    System.Int32 0 = 0

		    if (local4 == customizationCategory)

		        if ( == index)
                    goto INSN_18487D52C
                endif
		    endif
            
		    local4 += 1
		endwhile
        
		goto INSN_18487D53E
        
		return True

		INSN_18487D53E:
		ulong local7 = 0
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void RemoveAttachmentsOfType(ProjectM.CustomizationCategoryEnum customizationCategory)
		ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances> _CurrentAttached = this._CurrentAttached
		System.Int32 _Count = _CurrentAttached._Count
		ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances> _CurrentAttached2 = this._CurrentAttached
		T[] values = _CurrentAttached2.Values

		if ("{il2cpp array field local5->}" == customizationCategory)

		    this.RemoveAttachmentAtIndex(_Count) //(Int32 index)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void RemoveAttachmentAtIndex(System.Int32 index)
		ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances> _CurrentAttached = this._CurrentAttached
		ulong local3 = 0
		T[] values = _CurrentAttached.Values

		System.Boolean boolean = values.TryGetComponent<ProjectM.Hybrid.HybridModelRendererComponent>(local3) //(T& component)

		if (boolean != False)
		    ProjectM.Hybrid.HybridModelRendererComponent _HybridModelRendererComponent = this._HybridModelRendererComponent

		    _HybridModelRendererComponent.RemoveHybridRenderer(local3) //(HybridModelRendererComponent hybridRenderer)
		endif
        

		System.Boolean boolean2 = values.TryGetComponent<ProjectM.Hybrid.HybridModelAnimationListenerComponent>(local3) //(T& component)

		if (boolean2 == False)
            goto INSN_18487D8EE
        endif
		ProjectM.Hybrid.HybridModelAnimationComponent _HybridModelAnimationComponent = this._HybridModelAnimationComponent
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelAnimationListenerComponent> animationListeners = _HybridModelAnimationComponent.AnimationListeners

		System.Boolean boolean3 = animationListeners.Remove(local3) //(T item)

		INSN_18487D8EE:

		System.Boolean boolean4 = animationListeners.TryGetComponent<ProjectM.Hybrid.HybridEquipmentCloakComponent>(local3) //(T& component)

		if (boolean4 == False)
            goto INSN_18487D9D8
        endif
		UnityEngine.SkinnedMeshRenderer cloakBottom = this.CloakBottom
		ulong local15 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(cloakBottom, local15) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_18487D9D8
        endif
		UnityEngine.SkinnedMeshRenderer cloakBottom2 = this.CloakBottom
		ulong local19 = 0

		cloakBottom2.SetMaterial(local19) //(Material m)
		UnityEngine.SkinnedMeshRenderer cloakBottom3 = this.CloakBottom

		UnityEngine.GameObject gameObject = cloakBottom3.gameObject
		ulong local24 = 0

		gameObject.SetActive(local24) //(Boolean value)
		MagicaCloth.ColliderComponent[] cloakColliders = this.CloakColliders
		System.Int32 length = cloakColliders.Length

		if (local3 >= length)
            goto INSN_18487D9D8
        endif
		MagicaCloth.ColliderComponent colliderComponent = cloakColliders[local3]

		UnityEngine.GameObject gameObject2 = colliderComponent.gameObject
		ulong local31 = 0

		gameObject2.SetActive(local31) //(Boolean value)
		local3 += 1

		INSN_18487D9D8:
		  = local3.

		if (local3 >= gameObject2)
            goto INSN_18487DA3F
        endif

		UnityEngine.GameObject gameObject3 = local3.gameObject

		UnityEngine.Object.Destroy(gameObject3) //(Object obj)
		local3 += 1

		INSN_18487DA3F:

		UnityEngine.GameObject gameObject4 = local3.gameObject

		UnityEngine.Object.Destroy(gameObject4) //(Object obj)
		ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances> _CurrentAttached2 = this._CurrentAttached

		_CurrentAttached2.RemoveAtSwapBack(index) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	static System.Boolean TryFindBone(ProjectM.HybridEquipmentUser/BoneMapping[] skeletonBones, System.String boneName, System.Int32& index)
		ulong local3 = 0
		System.Int32 length = skeletonBones.Length

		if (local3 < length)
		    local3 += 2
		    local3 += local3

		    System.Boolean boolean = System.String.Equals(local3, boneName) //(String a, String b)

		    if (boolean == False)
		        local3 += 1
		    endif
            
		    index.m_value = local3
		    System.Int64 local7 = 1
		    return local7
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void AddComponent(Unity.Entities.World world, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity hybridEntity)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		world.AddComponentObject(hybridEntity, this) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager2 = world.EntityManager

		System.Boolean boolean = world.AddComponentData<ProjectM.HybridCurrentEquipment>()

		Unity.Entities.EntityManager entityManager3 = world.EntityManager

		System.Boolean boolean2 = world.AddComponentData<ProjectM.HybridCurrentCustomization>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	System.Void .ctor()

		MagicaCloth.ColliderComponent[] colliderComponentArray = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.HeadColliders = colliderComponentArray

		MagicaCloth.ColliderComponent[] colliderComponentArray2 = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.NeckColliders = colliderComponentArray2

		MagicaCloth.ColliderComponent[] colliderComponentArray3 = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.ChestColliders = colliderComponentArray3

		MagicaCloth.ColliderComponent[] colliderComponentArray4 = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.GutColliders = colliderComponentArray4

		MagicaCloth.ColliderComponent[] colliderComponentArray5 = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.PelvisColliders = colliderComponentArray5

		MagicaCloth.ColliderComponent[] colliderComponentArray6 = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.LeftLegColliders = colliderComponentArray6

		MagicaCloth.ColliderComponent[] colliderComponentArray7 = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.RightLegColliders = colliderComponentArray7

		MagicaCloth.ColliderComponent[] colliderComponentArray8 = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.LeftArmColliders = colliderComponentArray8

		MagicaCloth.ColliderComponent[] colliderComponentArray9 = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.RightArmColliders = colliderComponentArray9

		MagicaCloth.ColliderComponent[] colliderComponentArray10 = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.MountColliders = colliderComponentArray10

		MagicaCloth.ColliderComponent[] colliderComponentArray11 = System.Array.Empty<MagicaCloth.ColliderComponent>()
		this.CloakColliders = colliderComponentArray11

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	static System.Void .cctor()
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> list = new System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>()
		System.Int64 local1 = 20

		list..ctor(local1) //(Int32 capacity)
		ProjectM.HybridEquipmentUser._ColliderComponents = list
		System.Collections.Generic.List`1<UnityEngine.Transform> list2 = new System.Collections.Generic.List`1<UnityEngine.Transform>()
		System.Int64 local3 = 150

		list2..ctor(local3) //(Int32 capacity)
		 += 8
		ProjectM.HybridEquipmentUser._ColliderComponents = list2



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridEquipmentUser
	static System.Void <AddAttachment>g__SetColliders|36_0(System.Boolean con, MagicaCloth.ColliderComponent[][] colliders, ProjectM.HybridEquipmentUser/<>c__DisplayClass36_0& cpp2il__autoParamName__idx_2)

		if (con != False)
		    ulong local3 = 0
		    ulong local4 = 0
		    System.Int32 length = colliders.Length

		    if (local3 < length)
		        ulong local6 = 0
		        MagicaCloth.ColliderComponent[] colliderComponentArray = colliders[local4]

		        if (local6 < colliderComponentArray.Length)
		            //UNKNOWN CLASS OFFSET READ HERE
		            MagicaCloth.ColliderComponent colliderComponent = colliderComponentArray[local6]

		            local3.AddCollider(colliderComponent) //(ColliderComponent collider)
		            local6 += 1
		        endwhile
                
		        goto INSN_18487E372
                
		        local4 += 1
		    endif
            
		endif
        
		return
		throw new System.IndexOutOfRangeException()



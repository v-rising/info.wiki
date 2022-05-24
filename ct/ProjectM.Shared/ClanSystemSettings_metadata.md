Type: ProjectM.Gameplay.Clan.ClanSystemSettings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: InvitationReceivedSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MemberJoinedSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MemberOnlineSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MemberLeftSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Raiding_Attacked
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Raiding_Breached
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x68
		Has Default: False

	Field: Raiding_GolemSummoned
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ClanInviteReceivedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: PlayerInviteResultKey_Success
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x98
		Has Default: False

	Field: PlayerInviteResultKey_NotOnline
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: PlayerInviteResultKey_NoPlayerWithThatName
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: PlayerInviteResultKey_AlreadyInClan
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: PlayerInviteResultKey_AlreadyHasPendingInvite
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: PlayerInviteResultKey_ClanIsFull
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: PlayerInviteResultKey_NoSlotsToInvite
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: PlayerInviteResultKey_CantInviteSelf
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x108
		Has Default: False

	Field: PlayerInviteRequestResponseKey_Accept
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x118
		Has Default: False

	Field: PlayerInviteRequestResponseKey_Decline
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x128
		Has Default: False

	Field: PlayerInviteRequestResponseKey_TimeOut
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x138
		Has Default: False

	Field: LeaveClanResultKey_Success
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x148
		Has Default: False

	Field: LeaveClanResultKey_IsNotInClan
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x158
		Has Default: False

	Field: LeaveClanResultKey_ClanDoesNotExist
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x168
		Has Default: False

	Field: AcceptClanInviteResultKey_Success
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x178
		Has Default: False

	Field: AcceptClanInviteResultKey_NoInvitePresent
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x188
		Has Default: False

	Field: AcceptClanInviteResultKey_UnknownClan
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x198
		Has Default: False

	Field: AcceptClanInviteResultKey_IsAlreadyInClan
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: MemberOnlineMessage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: MemberOfflineMessage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: KickedMessage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: RoleChangedMessage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: Leader
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: Officer
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x208
		Has Default: False

	Field: Member
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x218
		Has Default: False

	Field: CastleWallBreached
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x228
		Has Default: False

	Field: CastleAttacked
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x238
		Has Default: False

	Field: NewSiegeWeapon
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x248
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x258
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02D1F3F0
		Ram Offset 0x182d205f0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D1EF60
		Ram Offset 0x182d20160
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02D1F3F0
		Ram Offset 0x182d205f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535

## Player extension methods

__(Shared)__ ``ply:CKit_GetChips() -> number``  
get the amount of chips this player has  

__(Shared)__ ``ply:CKit_CanAffordChips(chips: number) -> boolean``  
whether this player can afford `chips` amount of chips  

__(Server)__ ``ply:CKit_AddChips(chips: number, reason: string)``  
add `chips` chips to player chip balance. Can be negative to remove chips


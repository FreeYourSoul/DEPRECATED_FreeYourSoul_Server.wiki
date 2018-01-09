# FyS Protocol(FySP) doc 

FyS is protocol is enterely based on [Google Protobuff](https://github.com/google/protobuf),  
https://github.com/FreeYourSoul/FreeYourSoul_Protobuf/tree/433d611e9a1714fbea7389bf7866fef5b7b5460a   
  
[FySMessage.proto](https://github.com/FreeYourSoul/FreeYourSoul_Protobuf/blob/433d611e9a1714fbea7389bf7866fef5b7b5460a/FySMessage.proto) contains the base of any proto messages in the FyS project

Most message follow this pattern  
BASE {  
TYPE  
CONTENT  
}   
where TYPE make us able to determine the content that has been passed

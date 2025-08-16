export function type(name){
  if(name===undefined){ return 'undefined' };
  if(typeof name !== "object"){
    let t = String(typeof name);
    if(t==="function"){
      try{ let cn = new name(); return ""+cn.constructor; }
      catch(e){ return "function" };
    } else {return t};
  }
  else {
    if(name===null){ return 'null' };
    if(Array.isArray(name)){ return 'array' };
    let ot = Object.getPrototypeOf(name);
    try{
      if( String(ot)==='[object Object]' ){return 'final object'};
    } catch(e){};
    return ot;
  };
};

export function typelog(name){
  console.log( ""+type(name) );
};
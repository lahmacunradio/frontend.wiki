**Main steps**: 

1. For each relay stream, add a **new arcsi show** without a playlist (can be any string). 
   - Player will use show's name as title. 
2. Add **new episode** for the show (audio file may be missing). 
   - Player will use episodes's image and title as subtitle. 
3. Add relay stream in Liquidsoap custom configuration (follow template in file). 

**Limitations**: 
* Some show times are not handled properly (root cause: [link to code](https://github.com/lahmacunradio/frontend/blob/116605510f1b2aa521609a7dc2082740ad3d4e8c/app/components/RadioPlayer.vue#L522) and to [issue](https://github.com/lahmacunradio/frontend/issues/303))
   * Examples that work
      * Regular show `20h-20:59`, Relayed stream show `21-22h`
         * Note: e.g., at `21:30` the time is chopped to hour (21) and `20 <= 21 <= 21` so the relayed show will be shown (correctly)
   * Examples don't work
      * Regular show `20-21h`, Relayed stream show `21-22h` 
         * Note: e.g., at `21:30` the time is chopped to hour (21) and `20 <= 21 <= 21` so the regular show will be shown (wrongly)
         * Note: above good example shows a workaround (`20h-20:59`, a workaround as usually we display `20-21h` although shows end 2 minutes before their slot)
      * Regular show `20h-20:59`, Relayed stream show `21-01h` (stretching from one day to another)
         * Note: e.g., at `00:30` the time is chopped to hour (00) and `21 <= 00 <= 01` will not hold (and as a result, some undefined show will be displayed)
         *  Note: a viable workaround here may be to split the Relayed steam show like this: Relayed stream show I `21-23:59` and Relayed stream show II `00-01h` 


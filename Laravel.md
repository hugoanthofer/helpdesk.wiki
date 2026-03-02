``<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🎯 C'est quoi une migration ?</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">C'est le <strong>contrôle de version de ta base de données</strong>. Au lieu de créer les tables manuellement dans phpMyAdmin, tu les décris en PHP. Tout le monde sur le projet a la même base de données automatiquement.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📁 Structure d'une migration</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Chaque migration a <strong>2 méthodes</strong> :</p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copier dans le presse-papiers" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">php</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-php" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(129, 0, 194);">public</span><span> </span><span class="token token" style="color: rgb(129, 0, 194);">function</span><span> </span><span class="token token function-definition" style="color: rgb(0, 81, 194);">up</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> </span><span class="token token return-type" style="color: rgb(129, 0, 194);">void</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(43, 48, 59);">{</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(110, 118, 135);">// Ce qui se passe quand tu lances la migration</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(110, 118, 135);">// → créer/modifier une table</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(43, 48, 59);">}</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">public</span><span> </span><span class="token token" style="color: rgb(129, 0, 194);">function</span><span> </span><span class="token token function-definition" style="color: rgb(0, 81, 194);">down</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span> </span><span class="token token return-type" style="color: rgb(129, 0, 194);">void</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(43, 48, 59);">{</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(110, 118, 135);">// Ce qui se passe si tu annules</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(110, 118, 135);">// → supprimer/remettre à l'état d'avant</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(43, 48, 59);">}</span></span></code></pre></div></div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">⚡ Commandes essentielles</h3>
<div class="overflow-x-auto w-full px-2 mb-6">
Commande | Action
-- | --
php artisan make:migration create_tickets_table | Créer une migration
php artisan migrate | Exécuter toutes les migrations
php artisan migrate:rollback | Annuler la dernière migration
php artisan migrate:fresh | ⚠️ Tout supprimer et recréer
php artisan migrate:refresh --seed | Recréer + insérer des données de test
php artisan migrate:status | Voir quelles migrations ont tourné

</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">✏️ Modificateurs utiles</h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copier dans le presse-papiers" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">php</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-php" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(179, 74, 0);">$table</span><span class="token token" style="color: rgb(20, 24, 31);">-&gt;</span><span class="token token type-declaration" style="color: rgb(129, 0, 194);">string</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token single-quoted-string" style="color: rgb(0, 128, 0);">'avatar'</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(20, 24, 31);">-&gt;</span><span class="token token" style="color: rgb(0, 81, 194);">nullable</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">;</span><span>        </span><span class="token token" style="color: rgb(110, 118, 135);">// peut être NULL</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(179, 74, 0);">$table</span><span class="token token" style="color: rgb(20, 24, 31);">-&gt;</span><span class="token token type-declaration" style="color: rgb(129, 0, 194);">string</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token single-quoted-string" style="color: rgb(0, 128, 0);">'role'</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(20, 24, 31);">-&gt;</span><span class="token token" style="color: rgb(0, 81, 194);">default</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token single-quoted-string" style="color: rgb(0, 128, 0);">'client'</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">;</span><span>   </span><span class="token token" style="color: rgb(110, 118, 135);">// valeur par défaut</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(179, 74, 0);">$table</span><span class="token token" style="color: rgb(20, 24, 31);">-&gt;</span><span class="token token type-declaration" style="color: rgb(129, 0, 194);">string</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token single-quoted-string" style="color: rgb(0, 128, 0);">'email'</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(20, 24, 31);">-&gt;</span><span class="token token" style="color: rgb(0, 81, 194);">unique</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">;</span><span>           </span><span class="token token" style="color: rgb(110, 118, 135);">// valeur unique</span><span>
</span></span><span><span></span><span class="token token backtick-quoted-string" style="color: rgb(0, 128, 0);">``</span><span class="token token backtick-quoted-string" style="color: rgb(0, 128, 0);">`
</span></span><span>
</span><span>---
</span><span>
</span><span>## 🚀 Dans ton projet HelpDesk
</span><span>
</span><span>Tu auras besoin de créer ces migrations dans l'ordre :
</span><span><span class="token token backtick-quoted-string" style="color: rgb(0, 128, 0);">`</span><span class="token token backtick-quoted-string" style="color: rgb(0, 128, 0);">``</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(0, 128, 128);">1.</span><span> </span><span class="token token" style="color: rgb(0, 81, 194);">create_users_table</span><span>        </span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>déjà incluse </span><span class="token token package">par</span><span> Laravel</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(0, 128, 128);">2.</span><span> create_tickets_table
</span></span><span><span></span><span class="token token" style="color: rgb(0, 128, 128);">3.</span><span> create_comments_table
</span></span><span><span></span><span class="token token" style="color: rgb(0, 128, 128);">4.</span><span> create_attachments_table</span></span></code></pre></div></div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">💡 À retenir</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Ne jamais modifier</strong> une migration déjà exécutée en production → crée-en une nouvelle</li>
<li class="whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">migrate:fresh</code> efface <strong>tout</strong> → à utiliser seulement en développement</li>
<li class="whitespace-normal break-words pl-2">Les fichiers sont dans <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">database/migrations/</code></li></ul><!--EndFragment-->
</body>
</html>
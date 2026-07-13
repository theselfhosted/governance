Below is the practical version: what each license basically means, when you’d use it, and whether I’d recommend it for a new project. Treat this as a developer-friendly guide, not legal advice. SPDX is the standard short-ID system for identifying licenses, and OSI-approved licenses generally allow software to be used, modified, and shared under defined terms.  

License	SPDX ID	Succinct practical summary
1-clause BSD	BSD-1-Clause	Extremely permissive BSD-style license. Use, modify, redistribute, even commercially. Basically “keep the copyright notice.” Rare; most people use MIT/BSD-2 instead.
Academic Free License 3.0	AFL-3.0	Permissive license with more explicit legal language, including patent-related terms. Fine, but mostly redundant today; Apache-2.0 is usually clearer and more recognized.
Adaptive Public License 1.0	APL-1.0	Older/customizable open-source license. Not common. Avoid for new projects unless you specifically inherited it.
Apache License 2.0	Apache-2.0	Permissive like MIT/BSD, but with an explicit patent grant. Great for serious libraries, infrastructure, company-friendly projects, and anything where patents might matter.
Apache Software License 1.1	Apache-1.1	Older Apache license. Superseded by Apache-2.0. Don’t use for new projects.
Apple Public Source License 2.0	APSL-2.0	Apple-origin license with unusual terms. Open-source, but not broadly reusable in the way MIT/Apache/BSD are. Avoid unless working with old Apple-origin code.
Artistic License 1.0 Perl	Artistic-1.0-Perl	Old Perl ecosystem license. Historically important, but confusing compared with modern licenses. Use Artistic-2.0 if you need the Artistic family.
Artistic License 1.0	Artistic-1.0	Older Artistic license. Superseded and legally less clean. Avoid for new work.
Artistic License 2.0	Artistic-2.0	Modern Perl-style license. Allows broad use/modification but has conditions around preserving identity of the original work. Mostly useful for Perl-style ecosystems.
Attribution Assurance License	AAL	Permissive-ish but with explicit attribution/display requirements. Usually not worth choosing; MIT/BSD/Apache are better understood.
Blue Oak Model License	BlueOak-1.0.0	Modern permissive license written in plain language. Nice idea, but not as universally recognized as MIT/Apache/BSD.
Boost Software License 1.0	BSL-1.0	Very permissive license, common in C++/Boost world. Similar spirit to MIT/BSD, with minimal conditions. Good for libraries.
BSD + Patent	BSD-2-Clause-Patent	BSD-2-Clause plus an explicit patent grant. Similar goal to Apache-2.0 but simpler. Useful if you want BSD simplicity plus patent protection.
BSD-3-Clause Open MPI	BSD-3-Clause-Open-MPI	BSD-3 variant used by Open MPI. Permissive, but specialized. Use normal BSD-3 unless you are in that ecosystem.
CeCILL 2.1	CECILL-2.1	French/EU-oriented copyleft license compatible with GPL-style thinking. Useful for French/public-sector/legal-context projects, but GPL is more globally familiar.
CERN OHL Permissive 2.0	CERN-OHL-P-2.0	Permissive open-hardware license. Use for hardware designs when you want broad reuse without forcing derivatives open.
CERN OHL Strongly Reciprocal 2.0	CERN-OHL-S-2.0	Strong copyleft for hardware. Use if you want modified hardware designs to remain open. Hardware equivalent of “strong GPL-like sharing.”
CERN OHL Weakly Reciprocal 2.0	CERN-OHL-W-2.0	Weak copyleft for hardware. Modifications to the licensed design stay open, but larger combined systems can be more flexible.
CMU License	MIT-CMU	MIT-like permissive license with CMU wording. Fine when inherited, but use standard MIT for new projects.
CDDL 1.1	CDDL-1.1	File-level weak copyleft, associated with Solaris/OpenSolaris lineage. Allows proprietary larger works, but modified licensed files stay open. Niche today.
CDDL 1.0	CDDL-1.0	Same basic idea as CDDL 1.1: file-level copyleft. Known from Sun/ZFS. Useful when inherited, but not a default choice for new work.
Common Public Attribution License 1.0	CPAL-1.0	MPL-like license with network/app attribution requirements. Stronger attribution burden than most projects want. Avoid unless you specifically need visible credit.
Common Public License 1.0	CPL-1.0	Older IBM/Eclipse-style weak copyleft. Superseded by EPL. Use EPL-2.0 instead.
Computer Associates TOSL 1.1	CATOSL-1.1	Corporate-specific older license. Not reusable as a general project license. Avoid.
Cryptographic Autonomy License	CAL-1.0	Strong copyleft-ish license focused on user autonomy, including access to data/keys in networked systems. Interesting for decentralized apps, but much less common than AGPL.
CUA Office Public License	CUA-OPL-1.0	Older license, voluntarily retired. Don’t use for new projects.
Eclipse Public License 1.0	EPL-1.0	Older Eclipse weak copyleft. Superseded by EPL-2.0.
Eclipse Public License 2.0	EPL-2.0	Business-friendly weak copyleft. Changes to EPL-covered code stay open, but larger applications can remain proprietary. Common in Java/Eclipse ecosystems.
eCos License 2.0	eCos-2.0	GPL-based embedded-systems license with exceptions. Very niche. Use only if working with eCos-style code.
Educational Community License 1.0	ECL-1.0	Older education/research permissive license. Superseded by ECL-2.0.
Educational Community License 2.0	ECL-2.0	Apache-2.0-derived license for academic/educational projects. Fine, but Apache-2.0 is usually simpler unless your institution wants ECL.
Eiffel Forum License 1.0	EFL-1.0	Older Eiffel community license. Superseded. Avoid for new projects.
Eiffel Forum License 2.0	EFL-2.0	Permissive-ish niche license. Mostly redundant with MIT/BSD/Apache.
Entessa Public License 1.0	Entessa	Older company/project-specific license. Not a good general reusable choice.
EU DataGrid Software License	EUDatagrid	Older permissive license from EU research context. Mostly obsolete; use MIT/Apache/BSD.
European Union Public Licence 1.2	EUPL-1.2	EU official copyleft license, designed for European legal systems and compatibility with other licenses. Good for EU public-sector projects.
Fair License	Fair	Very short permissive license. Allows broad use with minimal conditions. Rare; MIT/0BSD are better recognized.
Frameworx License 1.0	Frameworx-1.0	Specialized/older license. Not recommended for new projects.
GNU AGPL v3	AGPL-3.0	Strongest common copyleft for web apps/SaaS. If someone modifies and runs it over a network, users must be able to get the source. Great if you want to prevent closed SaaS forks.
GNU GPL v2	GPL-2.0	Strong copyleft. If distributed with modifications or linked into derivative work, source must stay GPL. Classic Linux-era license. Watch compatibility with Apache-2.0.
GNU GPL v3	GPL-3.0	Strong copyleft like GPLv2, but adds patent protections, anti-tivoization rules, and better modern legal coverage. Use if you want strong open-source reciprocity.
GNU GPL v1	GPL-1.0	Original GPL. Historically important, superseded. Don’t use for new projects.
GNU LGPL v2.1	LGPL-2.1	Weak copyleft for libraries. Apps can use/link it without becoming GPL, but changes to the library itself stay open. Common for C/C++ libraries.
GNU LGPL v3	LGPL-3.0	LGPL with GPLv3-style patent/anti-lockdown protections. Good for libraries when you want improvements open but allow proprietary apps to use them.
GNU Library GPL v2	LGPL-2.0	Older LGPL. Superseded by LGPL-2.1/3.0.
Historical Permission Notice and Disclaimer	HPND	Simple permissive license, MIT-like. Fine when inherited, but MIT is more recognized.
IBM Public License 1.0	IPL-1.0	Older IBM weak-copyleft license. Not commonly reused today. EPL-2.0 is usually better.
ICU License	ICU	MIT-like permissive license used by ICU/Unicode-related software. Fine when inherited; MIT/Apache are more common for new work.
Intel Open Source License	Intel	Older Intel license, voluntarily retired. Don’t use for new projects.
IPA Font License	IPA	Font-specific license. Use only for fonts, not normal software.
ISC License	ISC	Very short permissive license, basically MIT/BSD-style. Great for simple libraries/tools; common in networking/OpenBSD-ish ecosystems.
Jabber Open Source License	—	Older Jabber/XMPP-era license, voluntarily retired. Avoid.
JAM License	Jam	Permissive license for Jam build tool lineage. Rare; use MIT/BSD unless inherited.
LaTeX Project Public License 1.3c	LPPL-1.3c	Special license for LaTeX packages. Allows modification but protects package identity/name compatibility. Use for TeX/LaTeX projects.
LBNL BSD Variant	BSD-3-Clause-LBNL	BSD-3 variant from Lawrence Berkeley National Lab. Fine when inherited, but use normal BSD-3 for new projects.
LiLiQ-P 1.1	LiLiQ-P-1.1	Québec permissive open-source license. Similar purpose to MIT/BSD but tailored to Québec/Canadian legal language.
LiLiQ-R+ 1.1	LiLiQ-Rplus-1.1	Québec strong copyleft license. Use if you want strong reciprocity in that legal context.
LiLiQ-R 1.1	LiLiQ-R-1.1	Québec weak/standard reciprocal license. Middle ground between permissive and strong copyleft.
Los Alamos BSD-3 Variant	—	Institution-specific BSD variant. Fine only when inherited; use standard BSD-3 for new work.
Lucent Public License 1.02	LPL-1.02	Older Lucent/Plan 9 related license. Mostly redundant today.
Lucent Public License 1.0	LPL-1.0	Older version, superseded by 1.02. Avoid for new work.
Microsoft Public License	MS-PL	Permissive Microsoft license. Allows commercial/proprietary use with attribution/license preservation. Fine, but MIT/Apache are more common.
Microsoft Reciprocal License	MS-RL	File-level copyleft from Microsoft. Modifications to licensed files must stay open; larger projects can be proprietary. Niche.
MirOS Licence	MirOS	Permissive BSD/MIT-like license. Rare; okay when inherited.
MIT No Attribution	MIT-0	MIT-style but removes attribution requirement. Very close to public-domain-style use while still being a license. Great for snippets/templates.
MITRE Collaborative Virtual Workspace License	—	Specialized retired license. Avoid.
Motosoto Open Source License	Motosoto	Older niche license. Not recommended for new projects.
Mozilla Public License 1.1	MPL-1.1	Older MPL. Superseded by MPL-2.0.
Mozilla Public License 2.0	MPL-2.0	Excellent middle-ground license. File-level copyleft: changes to MPL files stay open, but you can combine with proprietary code. Great for apps/libraries when you want improvements shared without GPL strictness.
Mozilla Public License 1.0	MPL-1.0	Older MPL. Superseded. Avoid for new projects.
Mulan Permissive Software License v2	MulanPSL-2.0	Chinese permissive license. Similar broad-use goal to Apache/MIT, with Chinese legal context. Use when that jurisdiction/community matters.
Multics License	Multics	Historical permissive-ish license. Not a modern default.
NASA Open Source Agreement 1.3	NASA-1.3	NASA-specific license with unusual terms. OSI-approved but often considered awkward. Avoid unless required by NASA-origin code.
NAUMEN Public License	Naumen	Niche older license. Not recommended for new projects.
Nokia Open Source License 1.0a	NOKIA	Old Nokia-specific license. Not recommended for new projects.
Non-Profit Open Software License 3.0	NPOSL-3.0	OSL-style copyleft restricted to non-profit framing. Niche; avoid unless you specifically need that structure.
NTP License	NTP	Very permissive MIT-like license used by NTP. Fine when inherited; MIT/ISC are more common.
Open Group Test Suite License	OGTSL	Special-purpose license for test suites. Not a normal software project license.
Open Logistics Foundation License 1.3	OLFL-1.3	Specialized license for logistics/open-standard style collaboration. Use only in that ecosystem.
Open Software License 2.1	OSL-2.1	Older OSL copyleft license. Superseded by OSL-3.0.
Open Software License 1.0	OSL-1.0	Older OSL. Superseded. Avoid.
OpenLDAP Public License 2.8	OLDAP-2.8	Permissive license used by OpenLDAP. Fine when inherited; redundant with BSD/MIT for new projects.
OSC License 1.0	OSC-1.0	International/public-sector style license. Rare; use only if required by context.
OSET Public License 2.1	OSET-PL-2.1	Special-purpose license for election/voting/public-trust software. Use only in that domain.
PHP License 3.0	PHP-3.0	Older PHP-specific permissive license. Superseded by 3.01, but still not ideal unless working on PHP itself.
PHP License 3.01	PHP-3.01	PHP-project-specific license. Fine for PHP internals/extensions, awkward for general software because of naming restrictions.
Python License 2.0	Python-2.0	Historical Python license. Fine when inherited, but don’t choose it for new projects.
RealNetworks Public Source License 1.0	RPSL-1.0	Company-specific source license. Not a good general open-source choice.
Reciprocal Public License 1.5	RPL-1.5	Strong reciprocal/copyleft license with broader “deployment” obligations than normal GPL-style licenses. Niche and risky for adoption.
Reciprocal Public License 1.1	RPL-1.1	Older RPL. Superseded by 1.5.
SIL Open Font License 1.1	OFL-1.1	Best default for fonts. Allows use, modification, redistribution; protects font names via reserved font names. Use for typefaces, not software.
Simple Public License 2.0	SimPL-2.0	Simplified GPL-like copyleft. Easier wording, less common. GPL/MPL are more recognized.
Sun Industry Standards Source License	SISSL	Retired Sun license. Don’t use.
Sun Public License 1.0	SPL-1.0	Older Sun/Mozilla-like license. Superseded by better options like MPL-2.0/CDDL/EPL.
BSD 2-Clause	BSD-2-Clause	Permissive, simple, company-friendly. Use, modify, sell, close-source, but keep copyright/license notice. Great default alternative to MIT.
BSD 3-Clause	BSD-3-Clause	Like BSD-2, but adds “don’t use our name to endorse your product.” Great permissive license for institutions/companies.
CNRI Python License	CNRI-Python	Historical Python-related license. Not for new projects.
EUPL 1.1	EUPL-1.1	Older European Union Public License. Superseded by EUPL-1.2.
MIT License	MIT	Simple permissive default. Anyone can use, modify, sell, and include in proprietary software, but they must keep your copyright/license notice. Great for libraries and small tools.
Nethack General Public License	NGPL	Niche game/community license. Not a general-purpose choice.
OCLC Research Public License 2.0	OCLC-2.0	Organization-specific license. Avoid for new general-purpose projects.
Open Software License 3.0	OSL-3.0	Strong copyleft license with network/deployment-style triggers. Similar motivation to AGPL, but less common.
PostgreSQL License	PostgreSQL	Very permissive MIT/BSD-like license. Excellent and simple, but usually only chosen for PostgreSQL-style lineage; MIT/BSD are more recognized.
Q Public License 1.0	QPL-1.0	Older Qt-era copyleft-ish license. Historically important, but LGPL/GPL/MIT are now more common for Qt-like use.
Ricoh Source Code Public License	RSCPL	Company-specific license. Not recommended for new projects.
Sleepycat License	Sleepycat	Strong copyleft-like license from Berkeley DB. If you redistribute software using it, source obligations can be broad. Niche.
Sybase Open Source Licence / Watcom	Watcom-1.0	Older Sybase/Open Watcom license. Not a modern default.
Universal Permissive License 1.0	UPL-1.0	Permissive license with explicit patent grant, created by Oracle. Similar use case to Apache-2.0, but less universally recognized.
University of Illinois/NCSA License	NCSA	Permissive MIT/BSD-like license. Fine, but mostly redundant with MIT/BSD/Apache.
Unlicense	Unlicense	Public-domain-style dedication plus fallback license. Use if you want people to do anything without credit, but CC0 or 0BSD/MIT-0 may be cleaner depending on context.
Vovida Software License 1.0	VSL-1.0	Older project/company-specific license. Avoid for new projects.
W3C Software and Document License	W3C-20150513	W3C-specific license for software/docs. Fine for W3C materials, not a general default.
wxWindows Library Licence	wxWindows	LGPL-like license with exception for binary distribution. Mostly useful for wxWidgets/wxWindows ecosystem.
X.Net License	Xnet	Permissive MIT-like license. Fine when inherited, but use MIT/BSD for new work.
zlib/libpng License	Zlib	Very permissive, simple license. Allows commercial/proprietary use; requires not misrepresenting origin and preserving notices. Great for small libraries.
Unicode License v3	Unicode-3.0	Unicode’s newer license for Unicode materials/data/software. Use for Unicode-origin data/software, not as a general app license.
Unicode DFS 2016	Unicode-DFS-2016	Older Unicode data/software license. Superseded by newer Unicode license versions.
Upstream Compatibility License 1.0	UCL-1.0	Special-purpose license for compatibility layers/reimplementations. Use only if that exact compatibility goal matters.
WordNet License	WordNet	Dataset/content-specific license for WordNet. Use only for WordNet-derived materials.
Zero-Clause BSD	0BSD	Public-domain-like permissive license. No attribution requirement. Great for tiny snippets, examples, templates, and code you truly don’t care to control.
Zope Public License 2.0	ZPL-2.0	Older permissive-ish Zope license. Superseded by ZPL-2.1.
Zope Public License 2.1	ZPL-2.1	Permissive license from Zope/Python ecosystem. Fine, but usually redundant with BSD/MIT/Apache.

My practical condensed version would be:

Goal	Use this
“Do whatever, no credit needed.”	0BSD, MIT-0, or CC0
“Do whatever, but credit me.”	MIT, BSD-2-Clause, ISC, Zlib
“Permissive, but with patent protection.”	Apache-2.0, BSD-2-Clause-Patent, UPL-1.0
“Keep modifications to my files open, but allow larger proprietary apps.”	MPL-2.0, EPL-2.0, CDDL-1.0
“Library can be used by closed-source apps, but library changes stay open.”	LGPL-2.1 or LGPL-3.0
“If they distribute modified software, they must open source it.”	GPL-3.0 or GPL-2.0
“If they run it as SaaS, they must open source changes too.”	AGPL-3.0
“Fonts.”	OFL-1.1
“Hardware designs.”	CERN-OHL-P-2.0, CERN-OHL-W-2.0, CERN-OHL-S-2.0
“EU/public-sector legal context.”	EUPL-1.2
“New normal software project.”	Usually pick MIT, Apache-2.0, MPL-2.0, LGPL-3.0, GPL-3.0, or AGPL-3.0
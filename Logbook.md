# 2018-05-30

current ticket: #45

I read documentation about i18ndude and translating string in general. For better understanding, I compared few packages such as this. Earlier today, I focussed on understanding buildout and fixing previous PR.

# 2018-06-04
current ticket: #290

I came back from Hackathon. There was few request change on the previous PR(#290).
I searched for various filters that could substitute the need of `to_boolean` but didn't find any.
I tried using default filter from jinja2 but that didn't work.
I'm stuck at #290.

# 2018-06-05
current ticket: #290, #292

We(Maik and I) concluded to use a custom filter and make a wrapper for `to_bolean` method and add unittest for this method and well as skeleton test to test new filter. Created a new issue for this and made changes in the same branch as for #290. Made sufficient changes in the templates as well.
I finished that work and started to work in the previous assigned ticket (#45).

...
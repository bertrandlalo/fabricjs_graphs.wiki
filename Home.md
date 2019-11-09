Fabricjs & Connecteurs
ExperQuiz edited this page yesterday · 2 revisions
Intégrer une interface à base de Fabricjs dans ExperQuiz:

En premier lieu pour définir des questionnaires avec cheminement dynamique
Ensuite aussi pour ajouter des types de questions par exemple poser des étiquettes dans des zones appropriées
Fabricjs
Fabricjs permet (entre autres) de:

Placer des objets dans un canvas, et disposer d'une UI pour les déplacer, rotationer, dimensionner
Constuire des objets dérivés (subclasses) avec des propriétés spécifiques
Définir des groupes d'objets, ainsi que des objets dérivés de groupes. C'est ce que l'on a fait pour représenter des questions
Définir des lignes et des paths SVG sur le canvas
Réagir à différents événements UI
Le besoin
Nous pouvons distinguer 2 couches dans notre besoin, au dessus de Fabricjs:

Une couche gérant objets et connecteurs, relativement générique
Une couche propre à ExperQuiz gérant précisément des questions.
La couche fabric-connect.js
On a des objets qu'on appellera "nodes", dérivés de fabric.Group, qui comportent un rectangle avec des points d'ancrage, des pods, sur les côtés On distinge des pods entrants et des pods sortants En drag-and-drop, on peut définir un connecteur partant d'un pod sortant, arrivant à un pod entrant. Une fois le connecteur défini, il est pérenne et reste accroché à ses deux nodes. Pour le supprimer, il suffit de faire un drag-and-drop partant du pod de départ, et arrivant nulle part.

Optionnellement, on pourrait avoir une notion de type de pods, et de compatibilité entre les pods.

Chaque pod a un nom, ou 'caption'.

On pourrait définir une liste de pods ainsi:

[ { "index": 0, "caption": "A", "type": "question-out", "in_out": "out", "side": "right", "align": "start", "color": "#ddd", "size": 5 }, { "index": 1, "caption": "B", "type": "question-out", "in_out": "out", "side": "right", "align": "start", "color": "#ddd", "size": 5 }, { "index": 3, "caption": "in", "type": "question-in", "in_out": "in", "side": "left", "align": "start", "color": "#aaa", "size": 5 } ]

On pourrait aussi définir les caractéristiques visuelles par type, et n'indiquer que les types pour chaque pod:

{ "podTypes": { "question_out": { "type": "question_out", "direction": "out", "side": "right", "align": "start", "color": "#ddd", "size": 5 }, "question_in": { "type": "question_in", "direction": "in", "side": "left", "align": "start", "color": "#aaa", "size": 5 } }, "pods": [ { "index": 0, "caption": "A", "type": "questionOut" }, { "index": 1, "caption": "B", "type": "questionOut", "color": "red"

  },
  {
    "index": 3,
    "caption": "in",
    "type": "questionIn"
  }
]
}

Ici, on autorise la redéfinition d'un attribut, mais par défaut chaque attribut est pris selon le pod_type.

Dans l'objet node, on a une propriété pods, qui est la liste des pods du node. Et on aura pu construire des dicts pour avoir une fonction node.getPodById() et node.getPodByCaption(), ou encore node.getPodByType(pod_type), ou même node.getPodBySide(side).

Toute la partie interne du node, hormis les pods, est du ressort de la couche supérieure. Par défaut on pourra quand même gérer un caption du node, affiché au milieu, mais qui a vocation à être remplacé par la classe dérivée.

Fonctions de gestion des connecteurs
Les connecteurs peuvent se définir de manière interactive (par glisser-déposer), ou bien par fonction.

node.create_link(from_pod, to_pod)
Chaque pod portant un lien vers son node parent, cela suffit, to_pod est lié à son node.

Mais on peut prévoir aussi:

node.create_link(from_pod_id, to_node_id, to_pod_id)
node.delete_link()
node.get_pod(pod_id)

